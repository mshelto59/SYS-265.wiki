SSH is used to remote into the terminal of another computer running an ssh server.
It commonly uses a username and password to log in, but it is possible to use keys to do a passwordless login.
To do this you would generate a key pair on the computer you want to control with `ssh-keygen -t rsa`.
Then copy the public key to the proper folder (~/.ssh/authorized_keys)
there is a script in the repo that creates a new user with the key on any machine it is run on at:
https://github.com/mshelto59/SYS-265/blob/master/linux/centos7/secure-ssh.sh