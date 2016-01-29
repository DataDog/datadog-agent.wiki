Do not run in privileged mode. Do not accept configuration from strangers but allow trusted parties to submit configuration changes. Trusted parties may be the local network with an API key. We will not store local credentials in Datadog to be sent over to the Agents, this is just too risky.

For privileged checks we need a separate  sandboxed runtime that communicates with the core in a very strict fashion.

### On Linux
- Use sudoer file ?
    - e.g.: `dd-agent ALL=(ALL) NOPASSWD:/usr/bin/find`


### On Windows
- ?