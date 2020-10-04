Windows Server Core:
Run sconfig and select 8 for network settings

Ubuntu Server:
since version 17.10 of Ubuntu, /etc/network/interfaces has been changed to use a package called netplan
go into /etc/netplan/ and find the appropriate yaml file.
The syntax is as follows:
`network:`
` version: 2`
` renderer: networkd`
` ethernets:`
` (your ethernet adapter name here):`
`  dhcp4: (yes or no)`
if you choose a static address:
`  addresses:`
`   - x.x.x.x/xx`
`  gateway4: x.x.x.x`
`  nameservers:`
`   addresses: [x.x.x.x, x.x.x.x]`

centOS:
run nmtui and select edit a connection
select the adapter and change the addresses as wanted.