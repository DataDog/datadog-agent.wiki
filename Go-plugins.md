### Scheduling

* Must run in a separate goroutine
* Must be able to have custom set intervals
* V1 of the Agent must have the following plugins:
    - CPU
    - Network
    - Disk
    - Memory
    - HTTP
    - TCP
    - SNMP

Note:
[gopsutil](https://github.com/shirou/gopsutil) will help a lot


### API
To be determined

### Versioning
As Go generates a compiled "fat" binary, it won't be possible to version go plugins without running one single process per plugin.
