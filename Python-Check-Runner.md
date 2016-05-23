Reference branch: https://github.com/DataDog/datadog-agent/tree/massi/check_runner_logic

Presentation: https://docs.google.com/a/datadoghq.com/presentation/d/1NfUkSESxjJ-emBm1gVsZuJl4Eg3i3O3vqQdEWboTdDU/edit?usp=sharing

Temporary dashboard: https://dd.datad0g.com/dash/5679/agent6

## Abstract
The component has the responsibility to search for, import and sequentially run Python checks shipped with the agent.

## Requirements
 * run only if needed (i.e. Python checks were found)
 * able to reload/update Python checks without restarting the whole process
 * checks can run sequentially
 * the component must be asynchronous (i.e. not blocking other agent operations)

## Basic architecture
TL;DR: Share memory by communication.

The [`Start`](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/agentmain/main.go#L59) function in the `agentmain` package fires the runner loop. After initializing the CPython environment, it executes the [`Runner`](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/checks/common.go#L21) in a separate goroutine. The `Runner` waits for `Check`s over an unbuffered channel and runs them as they arrive. We might execute more than one `Runner` (thus supporting concurrent checks), even if we don't know what are the implications at the CPython level (we should expect a low level of parallelism because of the `GIL`).

Python checks are [collected and imported](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/py/check.go#L81) once and stored in a local registry. We can support methods to reload the registry at runtime without restarting the process.

Using a timer, we extract `Check`s from the registry and send them to the processing channel so that the `Runner` can do its job. This way we can support different scheduling policies, for example using different timers for different set of checks, or using more than one channel as priority queues.

## Check
`Check` is an interface for types capable to be "run":
```
type Check interface {
	Run() (CheckResult, error)
	String() string
}
```
Using an interface for the run check loop opens the opportunity to run checks that are not defined in Python modules, like Go checks, without changing the design. In the short term, using interfaces makes testing a lot easier.

## PythonCheck
A `PythonCheck` is a simple `struct` implementing the `Check` interface:
```
type PythonCheck struct {
	Instance   *python.PyObject
	ModuleName string
	Config     CheckConfig
}
```
To create a new `PythonCheck`, use the factory function `NewPythonCheck` passing a pointer to the Python class object. The Python class constructor will be invoked and a pointer to the Python instance stored in the struct, ready to support calls to the `run` method. Search for and get an instance to the right Python class is not `NewPythonCheck`'s responsibility

## CollectChecks
`CollectChecks` is a function responsible to search for a list of Python module names passed in as a parameter in known filesystem paths (for now, the `checks` subfolder). Once found the Python module, it tries to import it. If success, it scans symbols within the module searching for an `AgentCheck` Python subclass. If found, it searches for a YAML config file using the naming convention `<module_name>.conf` in a known filesystem path (for now, `conf.d` subfolder). Data contained in the config file is unmarshalled, then `NewCheck` is called.

The function returns a list of `Check` instances, can be invoked multiple times and can run on a separate goroutine.

## Parse config files
We parse YAML configuration files in the Go world, storing results as interfaces in a map like this `rawData map[string]interface{}`. Since we need this configuration to instantiate its own Python check, we convert values in the maps to the right Python types and store them in a Python dictionary that is eventually passed to the check constructor. Even if the conversion uses a lot of reflection, given the fact configuration files are quite small and the whole process is executed in memory, performances penalties should be negligible, still it'd be useful to measure. To make the conversion/introspection process more readable, I used [this package](https://github.com/mitchellh/reflectwalk) from HashiCorp.

## Open issues
#### Marshal run results
`Run` is a method of the `Check` struct, it invokes the `run` method on a Python check instance and collects the results. What "results" are and which format we should use is still open, although the prototype is currently using JSON. My idea here is to keep using JSON and provide a set of benchmarks so we can easily evaluate the advantages of different formats (like binary formats) or different approaches.

## Further experiments
I was able to expose Go functions to Python checks running in the same process. This approach could be used to expose the DogstatsD server directly to Python, skipping entirely the JSON de/serialize process.