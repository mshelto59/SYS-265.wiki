* Install ansible on controller machine using 
* * `sudo apt-add-repository ppa:ansible/ansible`
`sudo apt-get update`
`sudo apt-get install sshpass ansible -y`
`sudo apt-get install python-pip python-setuptools -y`
`sudo pip install wheel pywinrm pywinrm[kerberos]`

* create and ssh key with `ssh-keygen`
* Copy key to client machines with `ssh-copy-id -i ~/.ssh/id_rsa.pub username@machine`

* make an inventory file with your machines in it. Simply list hostnames seperated by a newline
* * To categorize hosts put [categoryName] above the wanted hostnames

* You can execute commands on multiple hosts with `ansible all -a "command" -i inventory.txt`

* INSTALLING WEBMIN
* * Create a folder called roles for playbooks to be put in
* * install playbook with `ansible-galexy install semuadmin.webin -p roles`
* * This playbook has dependencies incompatible with CentOS 8.
* * * go into the tasks folder and nano into webmin.yml
* * * In the section labeled "Install supporting packages if required" replace "ntpdate" with "chrony" and delete "sntp"
* * Run the playbook with ansible-playbook -i inventory.txt webmin.yml
* * add port 10000 to the firewall with `ansible webmin -a "firewall-cmd --zone=public --permanent --add-port 10000/udp" -i inventory.txt`
