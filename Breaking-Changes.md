## CLI

### Linux

The main change is that only the _lifecycle commands_ (`start`/`stop`/`restart`/`status`) should be run with `sudo service`.

The other commands need to be run with the `datadog-agent` binary, located in the `PATH` by default.

| Agent5 Command                                  |  Agent6 Command                         | Notes      
| ----------------------------------------------- | --------------------------------------- | ----------------------------- |
| `sudo service datadog-agent start`              | `sudo service datadog-agent6 start`     | _service name subject to change_ |
| `sudo service datadog-agent stop`               | `sudo service datadog-agent6 stop`      | _service name subject to change_ |
| `sudo service datadog-agent restart`            | `sudo service datadog-agent6 restart`   | _service name subject to change_ |
| `sudo service datadog-agent status`             | `sudo service datadog-agent6 status`    | _service name subject to change_ |
| `sudo service datadog-agent info`               | `sudo datadog-agent status`             |  |
| `sudo service datadog-agent flare`              | `sudo datadog-agent flare`              |  |
| `sudo service datadog-agent`                    | `sudo datadog-agent --help`             | Display usage |
| `sudo -u dd-agent dd-agent check <check_name>` | `sudo -u dd-agent datadog-agent check <check_name>` | Run a check |

**NB**: If `service` is not available on your system, use:
* on `upstart`-based systems: `sudo start/stop/restart datadog-agent6`
* on `systemd`-based systems: `sudo systemctl start/stop/restart datadog-agent6`
