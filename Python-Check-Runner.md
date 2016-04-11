This is just a **proof of concept**, to be merged [here](Python-plugins) eventually.

Reference branch: https://github.com/DataDog/datadog-agent/tree/massi/check_runner_logic

## Abstract
The component has the responsibility to search for, import and sequentially run Python checks shipped with the agent.

## Requirements
 * run only if needed (i.e. Python checks were found)
 * able to reload/update Python checks without restarting the whole process
 * checks are run sequentially
 * the component must be asynchronous (i.e. not blocking other agent operations)

## Basic architecture
TL;DR: Share memory by communication.

The [`Start`](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/agentmain/main.go#L33) function in the `agentmain` package fires the runner loop. After initializing the CPython environment, it executes the [`Runner`](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/py/pycheckrunner.go#L95) in a separate goroutine. The `Runner` waits for `Check`s over an unbuffered channel and runs them as they arrive. We might execute more than one `Runner` (thus supporting concurrent checks), even if we don't know what are the implications at the CPython level.

Python checks are [collected and imported](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/py/pycheckrunner.go#L20) once and stored in a local registry. We can support methods to reload the registry at runtime without restarting the process.

Using a timer, we extract `Check`s from the registry and send them to the processing channel so that the `Runner` can do its job. This way we can support different scheduling policies, for example using different timers for different set of checks, or using more than one channel as priority queues.

## Check
`Check` is an interface for types capable to be run:
```
type Check interface {
	Run() (CheckResult, error)
	String() string
}
```
Not something that we might want for now, but using an interface for the run check loop opens the opportunity to run checks that are not defined in Python modules, like Go checks, without changing the design. In the short term, using interfaces makes testing a lot easier.

## PythonCheck
A `PythonCheck` is a simple `struct` implementing the `Check` interface:
```
type Check struct {
	Instance   *python.PyObject
	ClassName  string
	ModuleName string
	Config     CheckConfig
}
```
To create a new `Check`, use the factory function `NewCheck` passing a pointer to the Python class object. The Python class constructor will be invoked and a pointer to the Python instance stored in the `Check` struct, ready to support calls to the `run` method. Search for and get an instance to the right Python class is not `NewCheck` responsibility

## CollectChecks
`CollectChecks` is a function responsible to search for a list of Python module names passed in as a parameter in known filesystem paths (for now, the `checks` subfolder). Once found the Python module, it tries to import it. If success, it scans symbols within the module searching for an `AgentCheck` Python subclass. If found, it searches for a YAML config file using the naming convention `<module_name>.conf` in a known filesystem path (for now, `conf.d` subfolder). Data contained in the config file is unmarshalled, then `NewCheck` is called.

The function returns a list of `Check` instances, can be invoked multiple times and can run on a separate goroutine.

## Open issues
#### Parse config files
Given the fact we will parse YAML configuration files in the Go world, we need to find a way to pass configuration info to the Python class constructor invoked within `NewCheck`. The problem is that we don't have a fixed format for configuration files and we expect the YAML parser to return different data structures for different checks. We need to translate those data structures of type `map[interface{}]interface{}` to something Python can understand, like a dictionary of "things". We need to use a lot of reflection here, need to profile it even if I don't expect a huge impact since checks would be collected only at startup/reload.

#### Marshal run results
`Run` is a method of the `Check` struct, it invokes the `run` method on a Python check instance and collects the results. What "results" are and which format we should use is still open, although the prototype is currently using JSON. My idea here is to keep using JSON and provide a set of benchmarks so we can easily evaluate the advantages of different formats (like binary formats) or different approaches.

