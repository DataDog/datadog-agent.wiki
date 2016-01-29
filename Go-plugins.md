### Scheduling

* Must run in a separate goroutine
* Must be able to have custom set intervals
* V1 of the Agent must have the following plugins:
    - CPU / CPU by core
    - Network
    - Disk
    - Memory
    - HTTP
    - TCP
    - SNMP
    - NTP


### Gopsutil
[gopsutil](https://github.com/shirou/gopsutil) will help a lot and should be used.

However it might be missing some functionalities and we might have to fork/maintain it.

### API
To be determined

### Versioning
As Go generates a compiled "fat" binary, it won't be possible to version go plugins without running one single process per plugin.
