http://blog.csdn.net/u010214003/article/details/41963187

清楚掌握open、close、read、write、fopen、fgets、fclose、fwrite、fprintf等函数；知道open和fopen的区别；对于strcpy、strstr、strcmp、strncmp、strcasecmp、strcat、memset、memcpy

SHELL命令及编程《LINUX与UNIX Shell编程指南》我一直用它。内容包括ls–ltr、find、grep、tar、gzip、ftp、top、cp、mv、chmod、chown、useradd、env、vi、more、cat、paste、diff、tail、head、history、split、df、wc

#save from line to line by matching pattern
$sed -n '/train binary/,/set checkpoint/p' log_only_sil.log > log_only_sil_filenames.log    #print from xx to yy(use , to escape /)
$sed ‘/set checkpoint/q’ <file>    #print until pattern ‘set checkpoint’ found




when var.. is locked first check if using pip or apt-get install which is the right one, apt-get update, if not work, do following 
*     $sudo rm /var/lib/apt/lists/lock
*     $sudo rm /var/cache/apt/archives/lock




larger image size with the same net does not improve performance.Following strategies
A.find similar patches for training 	

B.crop seeds into parts, find similar parts, create patches of similar parts for training

A problem with port 8888 occurs, changed it to 8877 for localhost in ubuntu proxy setup.



*     $sudo rm /var/lib/dpkg/lock


h5py is working after following command
*     $pip install -U tensorflow –- user


standard 14.04 soruces list sudo nano /etc/apt/sources.list
deb http://archive.ubuntu.com/ubuntu/ trusty main restricted universe multiverse  
deb http://archive.ubuntu.com/ubuntu/ trusty-updates main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu/ trusty-backports main restricted universe multiverse
deb http://security.ubuntu.com/ubuntu trusty-security main restricted universe multiverse  
deb http://archive.canonical.com/ubuntu trusty partner    
deb http://extras.ubuntu.com/ubuntu trusty main 