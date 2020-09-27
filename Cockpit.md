Cockpit is a server control webGUI that seems similar to Webmin. It comes with centOS 8
Instructions on configuration are in the appropriate file in the code section of this git repo.


In order to add more machines, you must add the following format to a json file in /etc/cockpit/machines.d/
`{   `
 `"192.168.2.1": {`
        `"address": "ip of other machine",`
        `"port": 22,`
        `"visible": true,`
        `"color": "green"`
    `}`
`}`

restart cockpit with `sudo service cockpit restart`

then install cockpit on the other machine

Make sure that the authentication method you are using has a identical username and password on both machines. It is recommended to use AD in this case. If not, you can use ssh keys.