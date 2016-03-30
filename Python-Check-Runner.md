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

The [`Start`](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/agentmain/main.go#L30) function in the `agentmain` package fires the runner loop. After initializing the CPython environment, it executes the [`Runner`](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/py/pycheckrunner.go#L100) in a separate goroutine. The `Runner` waits for [Check](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/py/pycheckrunner.go#L21)s over an unbuffered channel and runs them as they arrive. This architecture might execute more than one `Runner` (thus running checks in parallel), even if we don't know what are the implications at the CPython level.

Python checks are [collected and imported](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/py/pycheckrunner.go#L62) once and stored in a local registry. We can support methods to reload the registry at runtime without restarting the process.

Using a timer, we extract `Check`s from the registry and [send them](https://github.com/DataDog/datadog-agent/blob/massi/check_runner_logic/py/pycheckrunner.go#L62) to the processing channel so that the `Runner` can do its job. This way we can support different scheduling policies, for example using different timers for different set of checks, or using more than one channel and use them as priority queues.

