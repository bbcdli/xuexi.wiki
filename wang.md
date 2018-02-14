subprocess

subprocess.Popen(list_of_cmd_in_string,stdout=subprocess.PIPE)

e.g 
list_of_cmd_in_string = ['python','app.py','arg1','arg2']

p = subprocess.Popen(list_of_cmd_in_string,stdout=subprocess.PIPE

#get output if all at once
output,ret = p.communicate()


sudo usermod -aG docker $USER    #type q to quit

rename –n s/’old_folder’/’new_folder’/ g ./old_folder*/

apt-get install terminator    #ctrl-shift-O,E,W(close)

 

export no_proxy=127.0.0.1

$env | grep proxy     #list environment definition for proxy

 

less /etc/passwd  #check all linux users

ps ax | grep python    #list python session, if error can kill

13480 pts/18   Tl     0:00 python controller_api.py        #this can be killed

13608 pts/18   S+     0:00 grep --color=auto python       #with auto python it is OK

$kill -9 13480

 

 

smart_git  task: ICC-1 implmement_simple_dataz_service

git checkout -b implmement_simple_dataz_service

 

git add .

 

1- develop s service

git commit -m "I6 #comment xx service"

git push origin <full name of branch name>

 

2- fix some bugs

git commit -m "I6 #comment "

git push origin <full name of branch name>

 

3- improve logging mechanism

git commit -m "I6 #comment xx"

git push origin <full name of branch name>

 

when ready to push, send push request (via website) or merge request if there is no ‘push request’ 

keep in mind: info need to get include: folder name and desc

sudo pip install flask

sudo pip install sqlalchemy  #sqlalchemy_util requirement need to be installed

sudo pip install requests

sudo pip install sqlalchemy-utils

 

run a flask app

/Documents/training$ python controller_api.py    #first start this app

~/Documents/training/client/commands$curl -X GET http://127.0.0.1:8000/info     #then open another terminal and 

type this command.   Expl:curl:a tool, -X  GET:web service http://127.0.0.1: IP 8000: port  /info: the function defined inside app route (@/info


~/Documents/training/datacenter $ curl --request GET '127.0.0.1:5001'

#     zhu yi shi xiang
1. mei ci yao shan dian jiu de config wenjian: After integration, run pyton __main__.py in root

$ ls ~/.spajm/   #check the config file should be copied to there

2. on remote pc start a service, at root of the project: $__main__.py –c config_dcenter.json

on local pc run: $curl -X GET http://<ip_addr_of_the_remote_pc>:<port_available>/



save docker on devbox, cannot use –o, instead directly: docker save <dockerimagename> <path to save.tar>

sudo docker rm $(sudo docker ps -q -f status=exited)     #remove all stopped container)

Not showing web browser, add the IP address of dev_box into .bashrc, then ‘source’ it

$source ~/.bashrc

hy@hy:~/Documents$ env | grep proxy        #should show follows

http_proxy=http://<ip>:<port>/

ftp_proxy=ftp://<ip>:<port>/

socks_proxy=socks://<ip>:<port>/

https_proxy=https://<ip>:<port>/

no_proxy=127.0.0.1,<ip>


#  git
https://github.com/tzutalin/labelImg
main steps
git add .  #only add new and modified, not deleted (recommend,should use this)

git add -A #completely replace folder

git add -u    #???

1- develop s service

git commit -m "ICC-166 #comment I develeoped a very good service"

git push origin implmement_simple_service

 

2- fix some bugs

git commit -m "IC-1(code) #comments what added"

git push origin implemement_simple_service

when ready to push, send push request or merge request if there is no ‘push request’

to team



open git bash in windows




