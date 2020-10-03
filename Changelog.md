* 8/31/2020 - 
* * Configured Network adapters to have proper bridgers attached in VCenter.
* * Configured Static WAN address on Firewall
* * Configured static LAN address on Win server, workstation, and Management Machine
* * Created mshelto.local domain on AD01
* * Linked MGMT01 to domain
* * Created DNS records (A and PTR) on AD01 for MGMT01, WKS01, and AD01.
* * Installed Remote Admin tools onto MGMT01
* 9/7/20 -
* * Configured and implemented DHCP on DHCP01
* * DHCP Failover on AD01
* * Added SNMP service to FW01, web01, and AD01
* * Added SNMP Tools on MGMT01
* * Added SNMP client on nmon02
* 9/9/20 -
* * Installed Greylog, logstash, elasticsearch on nmon02
* * Installed heartbeat on nmon02 to ping AD01
* * Installed MetricBeat on AD01
* 9/26/20 - 
* * Reset password for cent8
* * connected to LAN
* * set hostname to cent8
* * disallow root ssh
* * set ip address to 10.0.5.234
* 9/27/20-
* * Configured Cockpit on cent8
* * Connected cent8 to domain
* * added domain admins@mshelto.local to sudoers on web01 and cent8
* * Configured cockpit on web01
* * added web01 to domain
* * cent8 can manage web01 cockpit dashboard
* 10/3/20 - 
* * Set up docker01 with proper user, networking, and ssh permissions