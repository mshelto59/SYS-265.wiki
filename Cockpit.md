Cockpit is a server control webGUI that seems similar to Webmin. It comes with centOS 8
Instructions on configuration are in the appropriate file in the code section of this git repo.


In order to add more machines, you must add the following format to a json file in /etc/cockpit/machines.d/
`{   `
 `"192.168.2.1": {`
        `"address": "192.168.2.1",`
        `"port": 2222,`
        `"visible": true,`
        `"color": "green"`
    `}`
`}`