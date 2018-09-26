This guide will detail the steps required to go from an empty linux system to a working epics IOC using epicsmng.

## 1 - Install required packages

These packages are required to correctly build epics base and modules. If a required package is not installed the compilation will return an error and the user can check which package is missing.
 
 Ubuntu/Debian: ```sudo apt install git build-essential libreadline-dev re2c```
 
 CentOS/RHEL: ```sudo yum install git readline-devel make gcc gcc-c++```

## 2 - Install epics base

Epics base provides some useful utilities which will be used on the next steps and which are often used while developing an epics control system. These include the ``caget`` and ``caput`` shell commands. For this reason it is a good idea to have a version of epics base installed on the system. The easies way is:

```
wget https://epics-controls.org/download/base/base-3.15.5.tar.gz
tar xvfz base-3.15.5.tar.gz
rm base-3.15.5.tar.gz
sudo mkdir /opt/epics/
sudo mv base-3.15.5 /opt/epics/
cd /opt/epics/base-3.15.5/
make
echo "export PATH=\$PATH:/opt/epics/base-3.15.5/bin/linux-x86_64" >> ~/.bashrc
source ~/.bashrc
```

This will download the software, unpack it and build it in ``/opt/epics/base-3.15.5``. Any recent version can be choosen because this will only be used to get the useful utilities installed on the system, while epicsmng will use a different installation (can be a different version) of the base to build the IOCs and modules. Then the ``PATH`` environment variable is updated to look for binaries inside the epics base folders (you may have to change ``linux-x86_64`` with your architecture). This way they are now available as shell commands!

## 3 - Install epicsmng

```
git clone https://github.com/darcato/epicsmng.git
cd epicsmng
sudo sh install.sh
```

