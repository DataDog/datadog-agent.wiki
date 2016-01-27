We will not reimplement all integrations in whatever new language we pick for the core so we should be able to run the existing checks directly from the core. 

That likely means spawning a python runtime close to the core (in-memory).
RPC between the core and a self-standing python process is not terribly desirable for performance reasons.

[main.go](https://github.com/DataDog/datadog-agent/blob/master/src/go/main.go) is a POC that is able to start a python interpreter using [go bindings for the C Python API](https://github.com/sbinet/go-python)


### Scheduling
This collector would run in a separate go routine, one instance at a time sequentially (because of the GIL limitations that we won't be able to overcome in a single process model).

This implies to port all current "Network Checks" (python checks that runs asynchronously) to the Go plugin system:
  - HTTP Check
  - TCP Check
  - SNMP Check

This way we wouldn't have to bother and just keep checks run sequentially.

The other options to get python checks to run concurrently:
 - gevent greenlets
 - python threadpool (what we are using now)
 - [port of python 3.5 asyncio module to python 2.7](https://pypi.python.org/pypi/trollius)

Pros of running checks concurrently:
- Controlled interval, we can use that to properly compute as_count
- Agent doesn't block on a bad state

Cons:
- More complexity that can lead more critical bugs 
- Harder to debug

### python <-> go interface

- json
- binary format:
    - [Flat buffers](https://google.github.io/flatbuffers/) (Recommend by json for the new payload format but doesn't seem to have great perfs in python)
    - protobuf
    - msgpack
- Other ?

### API
Should be backward compatible with current plugins

### Versioning
Versioning will come thanks to the integration SDK

### Misc
The python interpreter should be loaded only if we have python checks enabled
