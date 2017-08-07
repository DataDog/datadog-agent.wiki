This page tracks the state of Unix Domain Sockets support for DogStatsD6 and its client libraries. It will evolve to include other "servers" (trace-agent) once they start implementing it.

# Background

Unix Domain Sockets (UDS) and network sockets (INET) share the same semantics, the main difference being that network sockets initiate connection via a (host, port) pair while UDS connect via a file path. Although subtle behavior differences (to be documented here) exists, **datagram** sockets are the equivalent of **UDP** stateless transmission and **stream** sockets mirror **TCP**'s stateful connection.

## Benefits

- Although sending UDP packets to `localhost:8125` works great on "bare metal" hosts, IP routing becomes a challenge on containerized environments. We would need to rely on orchestrator-specific routing configuration, and autodetection is hindered by UDP's lack of error detection. UDS works transparently through the docker volume system that is consistently supported on every orchestrator, allowing for a easier and standardized setup
- On most unices, sockets have an ancillary data channel for metadata. This allows us to retrieve the PID of the client and tag metrics accordingly. **As the implementations differ between unices, the first iteration will only support Linux**.

## Challenges

Although adding support for UDS will be easy as most languages handle both with the same semantics, some changes have to considered:

### Datagram sockets

- Contrary to UDP, datagram sockets have connection and transmission errors instead of silently dropping packets. Although that will be leveraged in the `strict mode` to allow for client-side error detections, we want the default mode to mimic the legacy mode and be resilient at the cost of packet drop
- Connection will fail if the server is not listening (starting / restarting / dead). Client needs to retry on error
- Connection will be dropped if the server has restarted. Client needs to disconnect and reconnect for communication to be restored
- Transmission is blocking: the kernel keeps an internal queue (its size in packets can be queried with `sysctl net.unix.max_dgram_qlen`), but blocks when it is full instead of dropping like UDP
  - if the queue is not full, the message will be directly queued and `send()` will return immediately
  - if the queue is full, `send()` **will** be blocking. If the language's stdlib does not provide a [non-blocking emulation](https://docs.python.org/2/library/socket.html#socket.socket.setblocking), using a very short timeout is an option

Although DogStatsD6 goroutine-based intake should avoid leading to full queues, we should handle this as many client applications are written around our calls being non-blocking.

### Stream sockets
To be investigated

# Servers

## DogStatsD6 state

- [x] Initial UDS support
- [ ] Telemetry (`datadog.dogstatsd.packet.count` and friends)
- [ ] UDS origin detection for container tagging
- [ ] Throughput benchmarks and optimization

# Client libraries state

|  | UDS traffic | Tested | Strict mode |
|--------|-------------|--------|-------------|
| [Python](https://github.com/DataDog/datadogpy) | [Yes](https://github.com/DataDog/datadogpy/pull/199) | Yes | No |
| [Ruby](https://github.com/DataDog/dogstatsd-ruby) | [PR](https://github.com/DataDog/dogstatsd-ruby/pull/55) | No | No |

# Implementing UDS support for statsd client libraries

## Configuration options

For consistency, we should use the same configuration option for all implementations, when it makes sense.

- `socket_path`: path to the UDS socket, passed as a string. If specified, it will take precendence over host/port options and disable UDP mode. As we might have to re-connect the socket if dsd restarts, we can't accept an initialized socket object

- `socket_strict_mode`: default behavior is to mimic UDP's silent packet dropping on errors with resilience and performance prioritized above data integrity. This option will enable error reporting on connection/transmission errors so that the using application can log/retry/divert data if they wish. Error reporting mechanism will be the language's most idiomatic mechanism (return value / exception / ...)

## Error handling

This is the default behavior the client library should use, if the `socket_strict_mode` option is not set, in order to mimic UDP's lack error handling. Based on the [datadogpy implementation](https://github.com/DataDog/datadogpy/pull/199#issuecomment-304624865), these are the type of errors one should expect, although specifics will vary from one language to another.

As logging can become very spammy (one line per packet if the server is down), we don't implement it to avoid performance issues. Strict mode should be used if that is needed: library will still drop the packet but raise an error/exception and leave the error handling to the client application. **Retry/queuing/redirecting logic should not be implemented in our libraries or accepted as PRs**.

### Connection

- **File not found**: the server has not started yet and didn't create the socket file. Client should drop the packet and retry connecting on the next one
- **Endpoint not connected / Connection refused**: the socket file exists but the server is not listening to it (socket was not deleted on exit). Client should abort the connection, drop the packet and retry connecting on the next one

### Transmission

- **Endpoint not connected**: the connection was valid but was dropped by the server (restart/exit). Client should close the connection, drop the packet and retry connecting on the next one. `Question: should we add one disconnect/connect/send retry in this specific case?`
- **Timeout / blocking call**: the server is not handling packets fast enough and the queue is full. Client should keep the connection open, but drop the packet. Reconnecting will not help.

Other transmission errors should be treated as one of these two cases, on the criteria of whether the connection must be re-established.

## Testing methodology

Start the dogstatsd6 server, either locally or with [the docker image](https://github.com/DataDog/datadog-agent/blob/master/Dockerfiles/dogstatsd/socat-proxy/README.md)

Write a loop that is sending a significant amount of packets to the statsd library. This python example sends 20k packets/seconds, which dogstatsd6 is able to handle on most systems:

```
def loop(s):
    while True:
        for x in xrange(1, 100):
            statsd_client.increment('custom_counter_socket')
        time.sleep(0.005)
```

- Start the client loop before dogstatsd6. Library should gracefully drop packets (and optionally throw errors if in strict mode)
- When dogstatsd6 creates the socket and starts listening, the UDS traffic should start automatically
- The metric should be stable on the frontend, and consistent with the value target set in the code
- The CPU usage of the client loop should be similar to UDP CPU usage, system load should be too
- When killing dogstatsd6, the client library should gracefully handle errors (drop packets, optionally throw errors if in strict mode). CPU usage should not increase significantly because of the error handling
- When dogstatsd6 re-spawns, the UDS traffic should resume automatically
- Shorten the reception buffer with `sysctl net.unix.max_dgram_qlen=5` and restart dogstatsd
- When dogstatsd6 stops processing packets (send the signal `SIGSTOP` / 19), the library drops the packets and does not stop. When resuming (send the `SIGCONT` / 18 signal),the UDS traffic should resume automatically