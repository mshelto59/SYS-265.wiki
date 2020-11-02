Seaweed FS
Description:
	Seaweed FS is a very odd filesystem that can receive and send data using a REST API endpoints. It also has a client program. This is a tutorial on getting it set up with replication. This tutorial will not cover failover, although it is possible.
Requirements:
	Two linux boxes – I used ubuntu server
	Seaweed FS Download
Steps:
On the box you and to be the primary:
1.	Download SeaweedFS:
wget htps://github.com/chrislusf/seaweedfs/releases/download/2.08/linux_arm64.tar.gz
2.	Extract the file
tar -xf linux_arm64.tar.gz
3.	Delete the old file
rm linux_arm64.tar.gz
4.	Set up folder structure
mkdir seaweedMaster
mkdir seaweedVolume
5.	Create a file called start.sh. This will be used to start up the different server components.
nano start.sh
6.	Insert the following into the file
./weed master -mdir “(location of seaweedMaster Folder)” -defaultReplication=001&
./weed volume -mserver=localhost:9333 -dataCenter=dc1 -rack=rack1 -dir=(path to seaweedVolume folder)&
./weed filer -master=localhost:9333 -peers=localhost:8888,(ip of replica box):8888&
7.	Make it executable
chmod +x ./start.sh
8.	On the secondary box follow steps 1-3.
9.	Set up folder structure
mkdir seaweedVolume
10.	Create a file called start.sh
nano start.sh
11.	Insert the following into the file
./weed volume -mserver=(ip of primary box):9333 -datacenter=dc1 -rack=rack1 -dir=”(path to seaweedVolume folder)”&
./weed filer -master=(ip of primary box):9333 -peers=localhost:8888,(ip of master box):8888&
12.	Make it executable
chmod +x ./start.sh
13.	Run start.sh on primary box, and then replication box
14.	Go to port 8888 on either box to upload and download files. They will then replicate to the other box.
15.	To mount directly on linux run as root
./weed mount -filer=(ip of either master or replicator):8888 -dir=(where you want to mount it to)&
