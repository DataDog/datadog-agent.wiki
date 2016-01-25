The current Datadog Agent started out of expediency as a fork from an existing project (@alq666 is the one to blame for this). We chose a Python-based source for productivity reasons and have since gutted the original code multiple times. Our primary objectives have been in designing and maintaining the current Agent:
Should never crash or exhaust a node’s resources.

* Easy to create new integrations.
* Easy to configure using files.
* Supports custom instrumentation via dogstatsD.
* Easy to package and distribute.
* Decent (but not exceptional) performance.
* Runs on Windows.
* Works in containerized environments.
