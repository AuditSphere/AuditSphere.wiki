Welcome to the AuditSphere wiki!

This will include the Documentation, Instructions, Research on SMB, and configuration tips. 

## Agent Architecture
Currently the agent captures network traffic to analyse SMB protocol related traffic.

Dumpcap is utilised to capture packets in ring buffer mode. Ring Buffer mode cause Dumpcap to run in "multiple files" mode. In "multiple files" mode, Dumpcap will write to several capture files. When the first capture file fills up, Dumpcap will switch writing to the next file and so on.

Tshark is utilised to dissect and filter packets.

Then the agent correlates information from multiple packets to get information about SMB server activity.

It is recommended to use elastic stack, graylog or other log management solutions for viewing the SMB activity logs. AuditSphere's log management Web Application requires some development time to make it suitable to use in production environment. I personally use elastic stack as it also collects logs of my other application and devices in my environment.

For better performance while packet capture usage of RamDisk solution is preferred.
ImDisk is a free ramdisk software for windows.

## Installation Steps
1. [Elastic Stack Guide](https://github.com/AuditSphere/AuditSphere/wiki/Elastic-Stack-Guide)
2. [ImDisk Installation Guide](https://github.com/AuditSphere/AuditSphere/wiki/ImDisk-Agent-Installation)
3. [AuditSphere Agent Configuration Guide](https://github.com/AuditSphere/AuditSphere/wiki/Agent-Configuration-Guide)
4. [Windows Agent Installation Guide](https://github.com/AuditSphere/AuditSphere/wiki/Windows-Agent-Installation)


