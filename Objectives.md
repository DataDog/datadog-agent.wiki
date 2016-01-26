The current Datadog Agent started out of expediency as a fork from an existing project (@alq666 is the one to blame for this). We chose a Python-based source for productivity reasons and have since gutted the original code multiple times. Our primary objectives have been in designing and maintaining the current Agent:
Should never crash or exhaust a node’s resources.

* Easy to create new integrations.
* Easy to configure using files.
* Supports custom instrumentation via dogstatsD.
* Easy to package and distribute.
* Decent (but not exceptional) performance.
* Runs on Windows.
* Works in containerized environments.

### A faster, tiny and high-performance core
Pick your favorite high-performance, static runtime (Go likely, Rust would be a nice prototype to compare) and implement dogstatsd and a network component that can handle tens or hundreds of thousands of metrics concurrently with minimal impact on the system (e.g. a modern laptop).
That core has no runtime dependencies (except libc) but can collect system metrics at a high-resolution if needed, given the proper message to turn it on.
Supervision should be included in this core so that we don’t bring another process in the mix (see gosup for instance).
Keep Python as an extension language
	

### We will not reimplement all integrations in whatever new language we pick for the core so we should be able to run the existing checks directly from the core. That likely means spawning a python runtime close to the core (in-memory).
RPC between the core and a self-standing python process is not terribly desirable for performance reasons.

### Versioned checks
	
Every check is versioned and the version is sent with the data to allow for on-the-fly transformations of data (e.g. to correct collection errors in the agent as data is ingested by Datadog).

### Reload, don’t restart

The current Agent requires a restart in order to pick up changes to its configuration (file-based, environment-based, network-based).

### Configuration can live anywhere and can be changed anytime
	We started with file-based YAML configuration, controlled by Chef or Puppet at scale. Containerized environments make this approach less natural (though we still need in the bare metal case).
In addition we want to support environment-based configuration (the Docker default) as well as an optional use of etcd/consul/zookeeper.

### Same security profile as current
Do not run in privileged mode. Do not accept configuration from strangers but allow trusted parties to submit configuration changes. Trusted parties may be the local network with an API key. We will not store local credentials in Datadog to be sent over to the Agents, this is just too risky.

For privileged checks we need a separate  sandboxed runtime that communicates with the core in a very strict fashion.
Limited, out-of-band Agent control

Not in complete contradiction with the previous point on security, we should allow simple control over the Agent:
* Start and stop
* Turn on high-resolution collection for a number of metrics
* Hidden feature just to be used for us by now

### An efficient and easy-to-use log parser
Extracting metrics from logs locally, without any further aggregation is attractive because it scales and is easy to implement on existing applications. Something similar to fluentd, where simple parsing patterns can process large files without wasting CPU cycles to extract metrics.

### Self-instrumentation and built-in status/debug
Since integrations represent a large portion of reasons why our users encounter an issue, we have developed over the years a number of tools to support them: status, info, flare. These should continue to exist in the new revision so that you can:
* send us your logs and sanitized configuration easily.
* see in real-time which checks are reporting.
* debug errors with enabled checks.
* self-reporting on agent resource utilization and errors

### Windows is a first-class citizen
Feature parity wherever we can. More generally speaking, we want the same platform support as our current Agent: this means CentOS 5 (EOL 2017).
