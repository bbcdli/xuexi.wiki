http://blog.csdn.net/u010214003/article/details/41963187

清楚掌握open、close、read、write、fopen、fgets、fclose、fwrite、fprintf等函数；知道open和fopen的区别；对于strcpy、strstr、strcmp、strncmp、strcasecmp、strcat、memset、memcpy

SHELL命令及编程《LINUX与UNIX Shell编程指南》我一直用它。内容包括ls–ltr、find、grep、tar、gzip、ftp、top、cp、mv、chmod、chown、useradd、env、vi、more、cat、paste、diff、tail、head、history、split、df、wc

#save from line to line by matching pattern
sed -n '/train binary/,/set checkpoint/p' log_only_sil.log > log_only_sil_filenames.log    #(use , to escape /)



when var.. is locked first check if using pip or apt-get install which is the right one, apt-get update, if not work, do following 
*     $sudo rm /var/lib/apt/lists/lock
*     $sudo rm /var/cache/apt/archives/lock
*     $sudo rm /var/lib/dpkg/lock


h5py is working after 
*     $pip install -U tensorflow –- user