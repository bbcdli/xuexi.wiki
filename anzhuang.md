caffe
search caffe framework in google
http://caffe.berkeleyvision.org/ search "install instructions"-"Ubuntu Installation for <17.04"
copy the lines and run them on root path of console
sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libhdf5-serial-dev protobuf-compiler
sudo apt-get install --no-install-recommends libboost-all-dev
CUDA is only for GPU
BLAS: sudo apt-get install libatlas-base-dev
if python still not installed, then install now
sudo apt-get install python
Now, for ubuntu from 14.04
sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev

click on "Continue with compilation." on the webpage
to install for python, first get the git link to caffe by going to https://github.com/BVLC/caffe and copy "Clone or download", copy the URL
going to console
hy:~$mkdir .local/install
hy:~$cd .local/install
hy:~/.local/install$git clone https://github.com/BVLC/caffe.git
go to copy "for req in $(cat requirements.txt); do pip install $req; done"

hy:~/.local/install$cd caffe
hy:~/.local/install/caffe$find -name requirements.txt
.python/requirements.txt
.examples/web_demo/requirements.txt
hy:~/.local/install/caffe$cd python
hy:~/.local/install/caffe/python$ for req in $(cat requirements.txt); do pip install $req; done
hy:~/.local/install/caffe/python$cd ..
hy:~/.local/install/caffe$python -m site    #to find where python is
USER_SITE: '/home/hy/.local/lib/python2.7/site-packages'
copy the above line and go to caffe webpage for compilation
hy:~/.local/install/caffe$cp Makefile.config.example Makefile.config
hy:~/.local/install/caffe$nano Makefile.config
inside editor
CPU_ONLY:=1
PYTHON_INCLUDE := /usr/include/python2.7 \
add the above copied line to here, make sure add "\" at the end of line
       /home/hy/.local/lib/python2.7/site-packages \
       /usr/lib/python2.7/dist-packages/numpy/core/include
quit with ctrl+x,enter
hy:~/.local/install/caffe$ls /home/hy/.local/lib/python2.7  #check
site-packages   #should be there
hy:~/.local/install/caffe$find /home/hy/.local/lib/python2.7/site-packages -name numpy  #check numpy is there
hy:~/.local/install/caffe$nano Makefile.config
inside editor
PYTHON_INCLUDE := /usr/include/python2.7 \
add inclue
       /home/hy/.local/lib/python2.7/site-packages/numpy/core/include
remove the third line 
quit with ctrl+x,enter
hy:~/.local/install/caffe$make all   #or 'make all -j 8' to only use 8 processors
there will be error, to solve it we need to add hdf5 file dir
the answer can be found by googling the error
/usr/include/hdf5/serial/
/usr/lib/x86_64-linux-gnu/hdf5/serial/
hy:~/.local/install/caffe$nano Makefine.config
inside editor
INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/include/hdf5/serial/
quit with ctrl+x,enter
hy:~/.local/install/caffe$find /usr/lib -name hdf5
/usr/lib/x86_64-linux-gnu/hdf5   #copy this line
hy:~/.local/install/caffe$nano Makefine.config
inside editor
LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib /usr/lib/x86_64-linux-gnu/hdf5/serial/
ctrl+x,enter
hy:~/.local/install/caffe$make clean   #whenever make change to Makefile you should use this
hy:~/.local/install/caffe$make all
hy:~/.local/install/caffe$make runtest    #runtest will also build and run the test
Now double check if caffe works
hy:~/.local/install/caffe$make pycaffe
finished building pychaffe
hy:~/.local/install/caffe$make pytest   #there will be error, pydot should be installed
if pydot was installed under other dir, it must be uninstalled now
sudo apt-get uninstall pydot
hy:~/.local/install/caffe$cd python
hy:~/.local/install/caffe/python$nano requirements.txt   #to see files
hy:~/.local/install/caffe/python$cd ..
hy:~/.local/install/caffe$pip install pydot
hy:~/.local/install/caffe$make pytest   #error, not found dot
hy:~/.local/install/caffe$sudo apt-get install dot
hy:~/.local/install/caffe$sudo apt-get install graphviz
check by importing
hy:~/.local/install/caffe$python
>>>import pydot
>>>exit()
hy:~/.local/install/caffe$make pytest
now check caffe
hy:~/.local/install/caffe$python
>>>import caffe
>>>exit()
hy:~/.local/install/caffe$cd python
hy:~/.local/install/caffe/python$ls    #its output should contain caffe 
hy:~/.local/install/caffe/python$python
>>>import caffe
>>>exit()
now we want to be able to import caffe from python from other dir
hy:~$python
>>>import caffe   #here will be error, no module named caffe
>>>exit()
hy:~$echo $PYTHONPATH 
             #it displays nothing, means not set correctly
one way you can set PYTHONPATH
hy:~$PYTHONPATH=/home/hy/.local/install/caffe/python
hy:~$python
>>>import caffe    #it works now

another way you can add the dir to system environment
(hy:~$export PYTHONPATH=               #to remove setting if you want to use second way)
hy:~$python
>>>import sys
>>>sys.path
['','/home/hy','/usr/lib/python2.7',....]
>>>sys.path.append('/home/hy/.local/install/caffe/python')
>>>import caffe    #now it works as well
>>>exit()

That's all.





















