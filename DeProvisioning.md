* DHCP01:
* * To deconfigure DHCP Failover:
* * Right Click on Scope and Select Deconfigure Failover
* * Remove DHCP Role on DHCP01 server

* * Verify AD01 is now handing out leases

* * Remove DHCP02 from domain using sconfig
* * Remove DHCP02 from MGMT01 Server Manager

* * Delete DHCP02 DNS Records

* WEB01
* * remove from domain with `realm leave (domain name) -U '(domain name)\(username)`
* * Delete WEB01 DNS records
* NMON02
* * stop graylog service with `service graylog-server stop`
* * backup graylogconfig from /etc/graylog/server/server.conf
* * Remove from DNS

* Docker01
* * Save docker containers with docker save (container name) -o output.tar
* * Note: These are too big to upload to github. I stored mine on nmon01
* * Delete DNS Records
