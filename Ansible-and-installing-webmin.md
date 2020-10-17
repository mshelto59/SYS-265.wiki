* Install ansible on controller machine using 
* * `sudo apt-add-repository ppa:ansible/ansible`
`sudo apt-get update`
`sudo apt-get install sshpass ansible -y`
`sudo apt-get install python-pip python-setuptools -y`
`sudo pip install wheel pywinrm pywinrm[kerberos]`

* create and ssh key with `ssh-keygen`
* Copy key to client machines with `ssh-copy-id -i ~/.ssh/id_rsa.pub username@machine`

* make an inventory file with your machines in it. Simply list hostnames separated by a newline
* * To categorize hosts put [categoryName] above the wanted hostnames

* You can execute commands on multiple hosts with `ansible all -a "command" -i inventory.txt`

* INSTALLING WEBMIN
* * Create a folder called roles for playbooks to be put in
* * install playbook with `ansible-galaxy install semuadmin.webin -p roles`
* * This playbook has dependencies incompatible with CentOS 8.
* * * go into the tasks folder and nano into webmin.yml
* * * In the section labeled "Install supporting packages if required" replace "ntpdate" with "chrony" and delete "sntp"
* * Run the playbook with ansible-playbook -i inventory.txt webmin.yml
* * add port 10000 to the firewall with `ansible webmin -a "firewall-cmd --zone=public --permanent --add-port 10000/udp" -i inventory.txt`
* * Playbook found here: [https://github.com/mshelto59/SYS-265/blob/master/ansible/playbooks/webmin.yml](https://github.com/mshelto59/SYS-265/blob/master/ansible/playbooks/webmin.yml)

* * Set up ansable on windows:
* * On the windows machine download: https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1
* * Run it. You may need to `Unblock-File (filename)` in powershell
* * On the Ansable machine, add a section called [windows] with the hostname. Also add a section called [windows:vars]
* * * you can find the full inventory file here: [https://github.com/mshelto59/SYS-265/blob/master/ansible/inventory.txt](https://github.com/mshelto59/SYS-265/blob/master/ansible/inventory.txt)

* To install notepad++ or other programs through Chocolaty through Ansable:
* * Make a playbook found here:
* * run with `ansible-playbook -i inventory.txt (playbook location) --ask-pass`
* * to uninstall, edit the playbook to have the line `state: absent` instead of `state: present`
* * You can find the playbook for windows and notpad++ here: [https://github.com/mshelto59/SYS-265/blob/master/ansible/playbooks/windows_software.yml](https://github.com/mshelto59/SYS-265/blob/master/ansible/playbooks/windows_software.yml)