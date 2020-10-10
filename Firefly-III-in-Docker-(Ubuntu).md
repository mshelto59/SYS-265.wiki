1. install docker with:
* `sudo apt update`
* `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`
* `sudo apt update`
* `apt-cache policy docker-ce`
* `sudo apt install docker-ce`
* `sudo apt install docker-compose`

2. make your user able to run docker commands
* `sudo usermod -aG docker (your username here)`
* Then log out and in again

3. create a folder called fireflyiii and cd into it
`mkdir fireflyiii`
`cd fireflyiii`

4. create a docker-compose file with the specifications found at this link: 
https://github.com/mshelto59/SYS-265/blob/master/firefly-iii/docker-compose.yml

5. create an .env file following the specifications found at this link:
* https://github.com/mshelto59/SYS-265/blob/master/firefly-iii/.env

6. start the container:
`docker-compose up -d`

7. Go to the ip address of the docker server. No port is needed as we are running on 80.
