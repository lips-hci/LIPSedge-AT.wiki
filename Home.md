#Welcom to LIPS' World#

#Table of Contents#

- [Introduction](#Introduction)

#Introduction#

LIPS is a leading company in Taiwan specialized in Time-of-Flight (ToF) and Stereo vision technology including middleware and hardware ranging from consumer to industrial products such as 3D Scanning, 3D Surveillance, Gaming, Smart TVs, Biometric Recognition, Robotics,…etc.
We have two different model for different user. See more introduction in 

This Wiki is for the user who

* Already has a LIPS 3D camera, LIPSedge DL, on hand and want to run example program.
* OR want to develop application with LIPS 3D depth camera.
* The target platform is Linux
* Develop application with OpenNI 1.5

If you don't have one and are interesting with it, please contact with us by e-mail [info@lips-hci.com](mailto:info@lips-hci.com)
If you are the user of LIPSedge AT, please see the LIPSedge AT wiki page.

#System Requirements#

* Ubuntu 14.04 or later


##Install OpenCV##

* Install required packages for building OpenCV 2.

```
sudo apt-get install cmake pkg-config libgtk2.0-dev
```

* Download OpenCV source code from https://github.com/opencv/opencv/releases.

* Extract and enter OpenCV root folder, for example

```
cd ~/opencv-2.4.11
```

* Create a folder for cmake and change directory to it, for example,

```
mkdir build && cd build
```

* Enter following command to generate cmake files

```
cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
```

* Once generation is done, enter make command to start the build

```
make
```

* Then, install OpenCV to your system, administrator permission may required.

```
sudo make install
```

##Install USB-1.0 library##

```
sudo apt-get install libusb-1.0-0
```

##Install LIPS camera SDK##

* Download SDK from [LIPS SDK] (http://www.lips-hci.com/products/sdk/)

* Extract the tarball of LIPS 3D depth camera SDK

* Enter the SDK folder and install the SDK with administrator permission

```
sudo ./install.sh
```


#Hardware Setup#

##LIPSedge AT##

##LIPSedge DL##

#Run Example Program#

##Environment setup##

##NiViewer##

##UDP server##

To run NiUDPServer, the depth camera module should be attached, and you should exactly know client's IP address. For example, client's IP address is 192.168.1.2:

```
./NiUDPServer 192.168.1.2
```

##UDP receiver##

And run NiUDPClient, you don't need camera module, but OpenCV should be installed well. And you also need to know server's IP address. For example, server's IP address is 192.168.1.10:

```
./NiUDPClient 192.168.1.10 fromClient
```

#Develop for PC Application#

##Install GIT##

```
sudo apt-get install git-core
```

##Download sample code##
Download the project into the SDK folder via Git clone form this repository.

```
git clone https://github.com/lips-hci/openni_linux.git LIPS_Sample
```

##Build Samples##

###The examples run on AT###

####NiRecorder####

```
cd LIPS_Sample/NiRecorder
CXX=g++ make
```

####NiSimpleViewer####

```
cd LIPS_Sample/NiSimpleViewer
CXX=g++ make
```

##### NiUDPServer #####

```
cd LIPS_Sample/NiUDPServer
CXX=g++ make
```

###The examples run on PC###

#### NiUDPClient ####

```
cd LIPS_Sample/NiUDPClient
CXX=g++ make
```


## Build your own application ##
You can base the samples we provided to develop your own application. What you need to know to edit Makefile are:

* Append the source files' name to SRC
* According the path related to SDK, modify the CPPFLAGS and LDFLAGS appropriately. i.e., you man need to add -I and -L to the correct location.
* You can also use Clang to compile your application by change CXX from g++ to clang.

# Develop for ARM Platform Application #

##Environment setup##

For LIPSedge AT developer, since LIPSedge AT is ARM-based CPU architecture platform, we suggest to use [docker] (https://www.docker.com/) to develop the application to save your time of establishing a cross-compile OpenNI-installed environment. You could pull the image from Docker Hub by following command

```
docker pull lips/aarch32_openni
```

Be noted, please install QEMU to emulate ARM CPU architecture on your work station, like the commands below:

```
apt-get install qemu qemu-user-static binfmt-support
update-binfmts --enable qemu-arm
```

Then you could use 'docker run' command to launch the container

```
docker run -it -v /usr/bin/qemu-arm-static:/usr/bin/qemu-arm-static lips/aarch32_openni /bin/bash
```

## Build LIPS Sample ##
Please refer the section "Download LIPS Sample Code" to download sample code from github, and modify the compile flags defined in Makefile, i.e., modify CPPFLAGS and LDFLAGS from

```
-I../../Include
-L../../Lib
```

to

```
-I/usr/include/ni
-L/usr/lib
```

Then compile the source in the same way

```
CXX=g++ make
```
