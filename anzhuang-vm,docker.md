## I. zhuang VM
Set up VM

#1 Proxy config

Browser – manual proxy config

HTTP proxy: 101.15.60.1, Port:9400 use this proxy for all protocols

Localhost, 127.0.0.1

#2 add proxy config to .bashrc file,  gedit .bashrc (look up again where exactly)

#Export proxy configuration for SIEMENS proxy

export http_proxy=http://101.15.60.1:9400

export https_proxy=https://101.15.60.1:9400

#3 add lines to apt.conf to enable installing from internet: sudo gedit /etc/apt/apt.conf

Acquire::http::Proxy "http://101.15.60.1:9400";

Acquire::https::Proxy "https://101.15.60.1:9400";

#4 apt-get update

#5 in VM set bidirectional

#6 install

sudo apt-get install virtualbox-guest-dkms

sudo apt-get install virtualbox-guest-utils

#7 create shared folder in VM menu(gemeinsame ordner)

Ordner ändern

Ordner-Pfad: D:\local_proj_share

Ordner-Name: LPS, check ‘auto einbinden’, ‘permenent erzeugen’

The folder /media/sf_LPS is now created

Inside VM cmd: sudo usermod –aG vboxsf <username>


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

< important: if here you have already set up environment, you must not set env in Dockerfile. Actually setting in Dockerfile alone does not work as well.

#after adding environment do reload, restart as follows
sudo systemctl daemon-reload

sudo systemctl restart docker

#verify environment, important
systemctl show --property=Environment docker

#should show: Environment=HTTPS_PROXY=https://proxy.example.com:80/

#then sudo run docker hello world

#example for building app to be used on docker https://docs.docker.com/get-started/part2/#build-the-app

$ sudo docker build –t friendlyname ./      #final arg is current path
