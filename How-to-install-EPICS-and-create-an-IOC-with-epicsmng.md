This guide will detail the steps required to go from an empty Linux system to a working epics IOC using epicsmng.

## 1 - Install required packages

These packages are required to correctly build epics base and modules. If a required package is not installed the compilation will return an error and the user can check which package is missing.
 
 Ubuntu/Debian: ```sudo apt install git build-essential libreadline-dev re2c```
 
 CentOS/RHEL: ```sudo yum install git readline-devel make gcc gcc-c++```

## 2 - Install epics base

Epics base provides some useful utilities which will be used on the next steps and which are often used while developing an epics control system. These include the ``caget`` and ``caput`` shell commands. For this reason it is a good idea to have a version of epics base installed on the system. The easiest way is:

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

This will download the software, unpack it and build it in ``/opt/epics/base-3.15.5``. Any recent version can be chosen because this will only be used to get the useful utilities installed on the system, while epicsmng will use a different installation (can be a different version) of the base to build the IOCs and modules. Then the ``PATH`` environment variable is updated to look for binaries inside the epics base folders (you may have to change ``linux-x86_64`` with your architecture). This way they are now available as shell commands!

## 3 - Install epicsmng

```
git clone https://github.com/darcato/epicsmng.git
cd epicsmng
sudo sh install.sh
```

## 4 - Create the epics IOC

This is the IOC which will contain your application, here it will be called ``myioc``. This is a common epics procedure and will use the ``makeBaseApp.pl`` command installed with the base.

```
mkdir myioc
cd myioc
makeBaseApp.pl -t ioc myioc
makeBaseApp.pl -i -t ioc myioc
```

Now the standard epics folder are present.

## 5 - Create the epicsmng configuration file

This describes the modules required by the IOC and their version. For example, if the application needs to use communicate via strings (using streamdevice), the file may look like:

```
base = R3.15.4
asyn = R4-33
streamdevice = 2.8.3
```

Each line represent a module and its version. The version has to be found in the git repository of the module as it is the git tag used to create the release. If you don't know the exact string of the version, try one and if epicsmng does not recognize it, it will print some examples of accepted versions for that module.

## 6 - Build modules

Save the configuration file as ``myconf.conf`` on the ``myioc`` directory and from there run:

```
epicsmng makemodules -j5 -v myconf.conf
```

This will download and build the specified modules. They will be installed in ``myioc/modules/myconf/``. Now each IOC has its modules built inside, so that different IOC on the same system can use different versions of the modules. The source code instead is shared.

The ``-j5`` option enables 5 threads for the compilations, while the ``-v`` option enable verbose mode. They are optional.

## 7 - Configure the IOC to use the modules

Now the IOC has to be configured to look for its libraries and dbd files inside the folders of the modules:

```
epicsmng configureioc myconf.conf
```

## 8 - Build the ioc

```
make distclean
make
```

## 9 - Run it!

```
cd iocboot/myioc
chmod +x st.cmd
./st.cmd
```

Now you can start to personalize it!