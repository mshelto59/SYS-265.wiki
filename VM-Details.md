WKS01:
* OS: Win 10
* Purpose: General workstation.
* LAN IP: 10.0.5.100

DHCP02:DELETED
* OS: Win Server Core 2019
* Purpose: Primary DHCP server
* Lan IP: 10.0.5.11

NMON02: DELETED
* OS: Centos 7
* Purpose: Network monitoring
* LAN IP: 10.0.5.12
* Graylog, logstash, elasticsearch installed.

AD01:
* OS: Win Server Core 2019
* Purpose: AD, DNS server
* LAN IP: 10.0.5.5
* MetricBeat installed
* SNMP Server installed
* DHCP Failover server

WEB01:DELETED
* OS: Centos7
* Purpose: Unsure
* Lan IP: 10.0.5.151
* SNMP server enabled
* cockpit enabled

MGMT:
* OS: Win Server 2019 (GUI)
* Purpose: Managing AD01 with a GUI using Remote Administration Tools.
* LAN IP: 10.0.5.10
* SNMP Tools installed

FW01:
* OS: PfSense
* Purpose: Firewall, router.
* WAN IP: 10.0.17.110
* LAN: 10.0.5.2
* SNMP enabled

Cent8:
* OS: CentOS 8
* Purpose: Learning CentOS 8
* LAN IP: 10.0.5.234
* Cockpit Enabled
* SSH Enabled

Docker01:DELETED
* OS: Ubuntu Server 18.04.5
* Purpose: Docker containers
* LAN IP: 10.0.5.154
* Docker Installed

AnsibleController:
* 