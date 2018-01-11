docker: zhuang zai VM-ubuntu 16.04 

#zhi hou, yao yong command systemctl he service fen bie qidong docker
 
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
