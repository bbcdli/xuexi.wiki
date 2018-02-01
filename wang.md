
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

 

when ready to push, send push request or merge request if there is no ‘push request’ 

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

