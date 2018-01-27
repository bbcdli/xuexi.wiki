# I. zhuang VM
Set up VM

1.     Proxy config
Browser – manual proxy config

HTTP proxy: 101.15.60.1, Port:9400 use this proxy for all protocols

Localhost, 127.0.0.1

#Follsowing item 2 is not used in the installation u3
2.     in root directory 'cd ~'  add proxy config to .bashrc file,  gedit .bashrc (look up again where exactly)
inside .bashrc file
*      #Export proxy configuration for proxy
*      export http_proxy=http://101.15.60.1:9400
*      export https_proxy=https://101.15.60.1:9400

3.     creating a new file 'apt.conf' and add lines to it to enable installing from internet: 
$ sudo gedit /etc/apt/apt.conf
inside apt.conf file
*      Acquire::http::Proxy "http://101.15.60.1:9400";
*      Acquire::https::Proxy "https://101.15.60.1:9400";

4.     apt-get update
5.     in VM set bidirectional    (ke yi kai zhe VM)
6.     install
*      $ sudo apt-get install virtualbox-guest-dkms
*      $ sudo apt-get install virtualbox-guest-utils

7.     create shared folder in VM menu(gong xiang wen jian jia)
Path: D:\local_proj_share

Folder-Name: ABC, xuan shang ‘auto connect’, ‘permenent erzeugen’

The folder /media/sf_ABC is now created   # 'sf_' will be added automatically as prefix

Inside VM cmd: 
*      $ sudo usermod –aG vboxsf your_VM_username  # !! Finally restart!!

# following is anther way, but not used very often now
Guest Additions

1.     Power on virtual machine
2.     Click "Devices" on the VirtualBox menu at the top of the screen
3.     Click "Install Guest Additions CD Image..."
4.     Follow the on-screen prompts as needed, enter your password, etc.
5.     Restart the virtual machine

Enable features

1.     Machine -> Settings -> General -> Advanced -> enable Shared Clipboard and/or Drag'n'Drop.
2.     Make sure View -> Auto-resize Guest Display is checked.

Show menu: right ^ + C, hide menu
Guest Additions

1.     Power on virtual machine
2.     Click "Devices" on the VirtualBox menu at the top of the screen
3.     Click "Install Guest Additions CD Image..."
4.     Follow the on-screen prompts as needed, enter your password, etc.
5.     Restart the virtual machine
#

Show menu: right ^ + C, hide menu


## # II.docker: zhuang zai VM-ubuntu 16.04 
1.     sudo apt-get remove docker docker-engine docker.io    #remove old
2.     $ sudo apt-get update
3.     $ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common  #allow apt to use repo
4.     $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -    #add key
5.     $sudo apt-key fingerprint 0EBFCD88    #verify it is '0EBFCD88'
6.     $ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
#set up stable repo
7.     $ sudo apt-get update   #update
8.     #methodI.#install  $ sudo apt-get install docker-ce        
(8).     #methodII(not used).#on production system, specific version should be installed, now always the newest. use following command to check version
apt-cache madison docker-ce

   #then install
   $ sudo apt-get install docker-ce=<VERSION>
9.     $ sudo docker run hello-world (if now proxy used it should work now, otherwise, see below to add proxy env)  #verify

1111111111111111111111111111
shell

sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

sudo apt-get update

sudo apt-get install -y docker-ce

sudo docker run hello-world

1111111111111111111111111111


#zhi hou, yao yong command systemctl he service fen bie qidong docker
## #jianli app 
In VM, refer to following page

https://docs.docker.com/engine/admin/systemd/#start-the-docker-daemon

*     $ sudo systemctl start docker 

*     $ sudo service docker start

#create a file and add environment into it
*     $ sudo mkdir -p /etc/systemd/system/docker.service.d

#if you are behind an HTTPS proxy server, create a file called /etc/systemd/system/docker.service.d/https-proxy.conf
inside this conf file
*     [Service]
*     Environment="HTTP_PROXY=http://proxy.example.com:443/"
*     Environment="HTTPS_PROXY=https://proxy.example.com:443/"

< important: also need to add setting in Dockerfile alone does not work as well. Do put the env setting lines just before the line for importing pip, not the very beginning of the Dockerfile>

#after adding environment do reload, restart as follows
*     $ sudo systemctl daemon-reload
*     $ sudo systemctl restart docker

#verify environment, important
*     $ systemctl show --property=Environment docker

#should show: Environment=HTTPS_PROXY=https://proxy.example.com:80/
*     $ sudo run docker hello world

#example for building app to be used on docker https://docs.docker.com/get-started/part2/#build-the-app

*     $ sudo docker build –t friendlyname ./      #final arg is current path
*     $ sudo docker run -p 4000:80 friendlyname   

2222
# basic docker commands

#save and copy the saved file. (example is the name of an image in 'docker images' list result)
*     $ docker save -o example > ../example.**tar**

#now in another computer, in which docker is installed you can load the copy of the image file

#after loading check with docker images, the file should be listed in the list now.
*     $ docker load -i example.**tar**

#run. use /bin/bash at the end to specify using shell to run. #can be run anywhere, as the image is loaded to docker
'docker run -i -t ubuntu:12.04 /bin/bash' or use 'docker run -i -t <ImageID8dbd9e392a96> /bin/bash'

*     $ docker ps -a #lists all containers, 
*     $ docker start <containerID>
*     $ docker attach <containerID>
edit container, exit

if want to create image from container, then use docker commit container_mingzi

*     $ docker commit -a <auther> -m <remark> <containerID> <imageRepoName>
*     $ docker images   #lists images
*     $ docker run -i -t -e ROOT_PASSWORD=root img_name    #use -e to specify environment
*     $ docker run image_name:tag_name   #simple run
*     $ sudo docker run -p 4000:80 example   #depends on what app is inside the docker image, here -p 4000:80 are the correct input arguments for the app
*     $ sudo docker -f fd484f19954f   #remove a docker image by specifying the ID, this works better than 'rmi repository_name'


#clean up images, containers that are dangling ( all not associated images)
*     $ docker system prune
*     $ docker system prune –a     #also remove any stopped containers
*     $ docker images –a   #list all images
*     $ sudo docker rmi $(sudo docker images -a -q)   #remove all non associated images with twice sudo command
*     $ docker rmi <image-ID> <image-tag>  #sometimes does not work
*     $ docker rmi <REPOSITORY>    #remove the name if it has the same tag and ID with others

#3333  https://www.civisanalytics.com/blog/using-docker-to-run-python/
#3 go to inside container and install most common dev env, commit

*      $ docker run -it <DockerImagename> /bin/bash       #/bin/bash is for enabling shell
*      $root@<containerIDxxx>: apt-get update  #now this cmd can be run behind proxy
*      $root@<containerIDxxx>: apt-get install python-dev  # numpy,os,sys,math are installed together with this package
*      $root@<containerIDxxx>: apt-get install python-pip
*      $root@<containerIDxxx>: apt-get install python-opencv
*      $root@<containerIDxxx>: pip install tensorflow
*      $root@<containerIDxxx>: pip install Pillow
*      $root@<containerIDxxx>: exit                   #exit container
*      $ docker commit containerID ImageRepositoryName        #commit



#4444 https://www.techrepublic.com/article/how-to-share-data-between-a-docker-container-and-host/

*      $ sudo docker run -it -d -P --name new_container_name -v /home/hy/data:/home<or_a_custom_path_created_before_and_commited> <ubuntuImageID> /bin/bash

<Note: if proxy is used, the options '-d -P' should not be added. See below>:
*      Create /home/hy/aggr in container, create /home/hy/container-data in host

*      $ docker run -it -v /home/hy/container-data: /home/hy/aggr ubuntu_aggr /bin/bash  # this is used when proxy is required      #ubuntu_aggr is a previously committed ImageID, in the container associated with this image the dir "/home/hy/aggr" has been already created.
output
*      $root@<new_container_ID>

in both cases, open another terminal and type
*      $ sudo docker ps -a             # find the corresponding containerID
*      $ sudo docker start <the_new_containerID>
*      $ sudo docker attach <the_new_containerID>        #press ENTER twice, then inside container, look for the linked dir /home/...


5555 you proxy shi anzhuang container 
1.     jian li Dockerfile
inside the file

*      #FROM python:2.7-slim
*      FROM ubuntu
*      #Set the working directory to /app
*      #WORKDIR /app
*      #Copy the current directory contents into the container at /app
*      #ADD . /app
*      #Set proxy server, replace host:port with values for your servers
*      ENV http_proxy "http://191.142.0.1:9200"
*      ENV https_proxy "https://191.142.0.1:9200"

<jieshi: FROM ubuntu means the app to be built is based on existed Image ubuntu. If no version is specified the lastest version will be pulled. Other commented WORKDIR, ADD are not important at this stage. Set proxy is important: Keyword ENV, http_proxy, https_proxy, format with space and " " for the addresses.>

2.     build the package containing the Dockerfile
*      $ docker build -t <DockerImageName> ./   # ./ is current location

3.     Now the most common dev environment can be installed even behind proxy

666 another way to use docker build when the environment should be installed at connection time
Create an extra file requirement.txt, in which some packages can be listed for installation at connection time
# Install any needed packages specified in requirements.txt. But this way does not work for proxy. Example:


# The Dockerfile example: Note Dockerfile has no .txt for the file name
*     RUN pip install --trusted -host pypi.python.org -r

*     # Make port 80 available to the world outside this container
*     # EXPOSE 80
*     # Define environment variable
*     # ENV NAME World
*     RUN apt-get update & & apt-get install -y pkg -config python-dev python-opencv libopencv-dev libhdf5-dev python-h5py

*     # Run app.py when the container launches
*     CMD["python", "train_ssh.py"]



#III. ssh
*     ssh -X abc@197.0.0.1     #abc@197.0.1 shi ip of server or another computer
enter password: 123, if success it will show from ip
 

Transfer files from VM to server using scp: log into server, then open another terminal in VM and type command:
*     $ scp -v -r /home/Documents/local_data/ abc@197.0.0.1:/home/adas_server/Li/Data/ 
jieshi: option -v: move files, option -v -r: move folders

Move folder From server to VM, also type command in VM:
*     $ scp -v abc@197.0.0.1: /home/adas/Li/Data/some.jpg. /host_current_path
*     exit     #type exit to quit a ssh session

ssh - Y( or -X) y@ <ip>, pw:, sometimes it can only access to one assigned folder, so when transferring file make sure the destination is correct


Erstellen der ssh-configuration unter <home>\.ssh\config

#copy Keys

#copy id_rsa_ccbox_deploy to <home>\.ssh\config\keys

#you shi xu yao zhuang 'connect'

sudo apt install connect-proxy

Zugriff auf tunnellister testen

ssh tunnellister@y_tunnel(gai le)

Zugriff auf Teststand testen

ssh testmxa-130(ke neng qita)

Zugriff auf Anlage testen

ssh testbox-203(ke neng qita)
