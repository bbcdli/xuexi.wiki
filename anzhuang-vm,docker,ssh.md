## I. zhuang VM
Set up VM

#1 Proxy config

Browser – manual proxy config

HTTP proxy: 101.15.60.1, Port:9400 use this proxy for all protocols

Localhost, 127.0.0.1

#Follsowing item 2 is not used in the installation u3
#2 in root directory 'cd ~'  add proxy config to .bashrc file,  gedit .bashrc (look up again where exactly)

#Export proxy configuration for SIEMENS proxy

export http_proxy=http://101.15.60.1:9400

export https_proxy=https://101.15.60.1:9400
############

#3 creating a apt.conf file and add lines to it to enable installing from internet: sudo gedit /etc/apt/apt.conf

Acquire::http::Proxy "http://101.15.60.1:9400";

Acquire::https::Proxy "https://101.15.60.1:9400";

#4 apt-get update

#5 in VM set bidirectional    (ke yi kai zhe VM)

#6 install

sudo apt-get install virtualbox-guest-dkms

sudo apt-get install virtualbox-guest-utils

#7 create shared folder in VM menu(gemeinsame ordner)

Ordner ändern

Ordner-Pfad: D:\local_proj_share

Ordner-Name: ABC, check ‘auto connect’, ‘permenent erzeugen’

The folder /media/sf_ABC is now created   # 'sf_' will be added automatically as prefix

Inside VM cmd: sudo usermod –aG vboxsf your_VM_username  # !! Finally restart!!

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
1#remove old
sudo apt-get remove docker docker-engine docker.io
2#
sudo apt-get update
3#allow apt to use repo
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
4#add key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

5#verify it is '0EBFCD88'
udo apt-key fingerprint 0EBFCD88

6#set up stable repo
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

7#update
sudo apt-get update

8I.#install
sudo apt-get install docker-ce

8II.#on production system, specific version should be installed, now always the newest. use following command to check version
apt-cache madison docker-ce

   #then install
   sudo apt-get install docker-ce=<VERSION>


9#verify
sudo docker run hello-world (if now proxy used it should work now, otherwise, see below to add proxy env)

1111111111111111111111111111
shell
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common
add key curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install -y docker-ce
sudo docker run hello-world
1111111111111111111111111111


#zhi hou, yao yong command systemctl he service fen bie qidong docker
## #jianli app 
In VM, refer to following page

https://docs.docker.com/engine/admin/systemd/#start-the-docker-daemon

$ sudo systemctl start docker 
$ sudo service docker start

#create a file and add environment into it
$ sudo mkdir -p /etc/systemd/system/docker.service.d

#if you are behind an HTTPS proxy server, create a file called /etc/systemd/system/docker.service.d/https-proxy.conf

[Service]

Environment="HTTP_PROXY=http://proxy.example.com:443/"

Environment="HTTPS_PROXY=https://proxy.example.com:443/"

< important: also need to add setting in Dockerfile alone does not work as well. Do put the env setting lines just before the line for importing pip, not the very beginning of the Dockerfile>

#after adding environment do reload, restart as follows
sudo systemctl daemon-reload

sudo systemctl restart docker

#verify environment, important
systemctl show --property=Environment docker

#should show: Environment=HTTPS_PROXY=https://proxy.example.com:80/

#then sudo run docker hello world

#example for building app to be used on docker https://docs.docker.com/get-started/part2/#build-the-app

$ sudo docker build –t friendlyname ./      #final arg is current path
$ sudo docker run -p 4000:80 friendlyname   

2222
basic docker commands
2222
#save and copy the saved file. (example is the name of an image in 'docker images' list result)
docker save -o example > ../example.**tar**
#now in another computer, in which docker is installed you can load the copy of the image file
#after loading check with docker images, the file should be listed in the list now.
docker load -i example.**tar**

#run. use /bin/bash at the end to specify using shell to run. #can be run anywhere, as the image is loaded to docker
'docker run -i -t ubuntu:12.04 /bin/bash' or use 'docker run -i -t 8dbd9e392a96 /bin/bash'

$ docker ps   #lists containers, 
$ docker start <containerID>
$ docker attach <containerID>
edit container, exit
if want to create image from container, then use docker commit container_mingzi
$ docker commit -a <auther> -m <remark> <containerID> <imageRepoName>
$ docker images   #lists images

$ docker run -i -t -e ROOT_PASSWORD=root img_name    #use -e to specify environment
$ docker run image_name:tag_name   #simple run

$ sudo docker run -p 4000:80 example   #depends on what app is inside the docker image, here -p 4000:80 are the correct input arguments for the app

$ sudo docker -f fd484f19954f   #remove a docker image by specifying the ID, this works better than 'rmi repository_name'


#clean up images, containers that are dangling ( all not associated images)
$ docker system prune

$ docker system prune –a     #also remove any stopped containers

$ docker images –a   #list all images

$ sudo docker rmi $(sudo docker images -a -q)   #remove all non associated images with twice sudo command

$ docker rmi <image-ID> <image-tag>  #sometimes does not work

$ docker rmi <REPOSITORY>    #remove the name if it has the same tag and ID with others

#3333  https://www.civisanalytics.com/blog/using-docker-to-run-python/
#Installation in docker
apt-get install python-dev python-pip python-opencv
apt-get install keras

pip install Pillow
pip install gedit

#4444 https://www.techrepublic.com/article/how-to-share-data-between-a-docker-container-and-host/
sudo docker run -it -d -P --name new_container_name -v /home/hy/data:/home<or_a_custom_path_created_before_and_commited> <ubuntuImageID> /bin/bash

in another terminal

sudo docker ps -a   #find the corresponding containerID

sudo docker start <containerID>

sudo docker attach <containerID> #press ENTER twice, then inside container, look for the /home








#III. ssh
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
