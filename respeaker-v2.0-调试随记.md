改变唤醒语就只有两个步骤：
1、把模型复制到/usr/share/respeaker/snowboy/resources 文件夹 
2.sudo nano /etc/respeaker/respeakerd.conf修改snowboy_model_path的值对吧

/home/respeaker/.local/lib/python2.7/site-packages/avs/config.py 配置client id

/home/respeaker/.local/lib/python2.7/site-packages/voice_engine


sdk/dueros_core.py 中修改host_url到 'dueros-h2-dbp.baidu.com' 

Python DuerOS SDK已经可以正常使用真机测试第三方技能了.

https://xiaodu.baidu.com/saiya/auth/18b22d2b1e73372047dba0c4b5442615

arecord -Dhw:0,0 -f S16_LE -r 16000 -c 2 hello.wav
aplay -Dhw:0,1 -r 16000 -c 2 hello.wav

sudo apt-get install libsox-fmt-all


amixer cset numid=3,iface=MIXER,name='Master Playback Volume' 50%  设置音量
amixer contents
amixer controls查看可以修改的声卡参数



首先通过ps命令查找进程对应的进程id：【ps -ef | grep 进程名】； 
然后再通过kill命令杀死这个进程：【kill -9 进程id】。


linux测试服务器
ip:10.171.6.20
name:root
password:Huanuo@123.



从centos7开始使用systemctl来管理服务和程序，包括了service和chkconfig。


[root@localhost ~]#systemctl list-unit-files|grep firewalld.service            --防火墙处于关闭状态
firewalld.service                          disabled
　　或者


[root@localhost ~]#systemctl status firewalld.service
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; disabled; vendor preset: enabled)
   Active: inactive (dead)
   关闭防火墙：

systemctl stop firewalld.service #停止firewall
systemctl disable firewalld.service #禁止firewall开机启动


启动一个服务：systemctl start firewalld.service
关闭一个服务：systemctl stop firewalld.service
重启一个服务：systemctl restart firewalld.service
显示一个服务的状态：systemctl status firewalld.service
在开机时启用一个服务：systemctl enable firewalld.service
在开机时禁用一个服务：systemctl disable firewalld.service
查看服务是否开机启动：systemctl is-enabled firewalld.service;echo $?
查看已启动的服务列表：systemctl list-unit-files|grep enabled


查看CentOS版本方法  
 
有以下命令可以查看：

# lsb_release -a
LSB Version:    :core-3.1-ia32:core-3.1-noarch:graphics-3.1-ia32:graphics-3.1-noarch
Distributor ID: CentOS
Description:    CentOS release 5.4 (Final)
Release:        5.4
Codename:       Final


这个命令适用于所有的linux，包括Redhat、SuSE、Debian、Centos等发行版。


getconf LONG_BIT 查看系统是多少位的

root@MyMail ~ # uname
Linux
root@MyMail ~ # uname -r
2.6.18-164.el5
[root@localhost ~]# uname -a
Linux localhost.localdomain 2.6.18-194.el5 #1 SMP Fri Apr 2 14:58:35 EDT 2010 i686 i686 i386 GNU/Linux


以下二种方法适用于RedHat,CentOS

root@MyMail ~ # cat /etc/redhat-release
CentOS release 5.4 (Final)

登录到linux执行rpm -q redhat-release

#rpm -q redhat-release
或CentOS

root@MyMail ~ # rpm -q centos-release
centos-release-5-4.el5.centos.1


当前centos 版本与redhat对应的版本的命令
# cat /proc/version
Linux version 2.6.9-78.ELsmp (mockbuild@builder16.centos.org) (gcc version 3.4.6 20060404 (Red Hat 3.4.6-10)) #1 SMP Fri Jul 25 00:04:28 EDT 2008


sudo nano tcp_client_STT.c
gcc -o tcp_client_STT tcp_client_STT.c
gcc -c -fPIC -o tcp_client_STT.o tcp_client_STT.c
gcc -shared -o tcp_client_STT.so tcp_client_STT.o
python Baidu_STT.py
sudo nano Baidu_STT.py

将C语言变异成.so库


 respeakerd --hotword-engine=snowboy    中途退出播放 ,用此条命令可重新挂socket 

 sudo apt-get install sox libsox-fmt-all  安装sox
 
 linux下解压打包命令
.tar
解包：tar xvf FileName.tar
打包：tar cvf FileName.tar DirName
（注：tar是打包，不是压缩！）
———————————————
.gz
解压1：gunzip FileName.gz 解压2：gzip -d FileName.gz 压缩：gzip FileName
.tar.gz 和 .tgz
解压：tar zxvf FileName.tar.gz
压缩：tar zcvf FileName.tar.gz DirName
———————————————
.bz2
解压1：bzip2 -d FileName.bz2 解压2：bunzip2 FileName.bz2 压缩： bzip2 -z FileName
.tar.bz2
解压：tar jxvf FileName.tar.bz2
压缩：tar jcvf FileName.tar.bz2 DirName
———————————————
.bz
解压1：bzip2 -d FileName.bz 解压2：bunzip2 FileName.bz 压缩：未知
.tar.bz
解压：tar jxvf FileName.tar.bz
压缩：未知
———————————————
.Z
解压：uncompress FileName.Z
压缩：compress FileName
.tar.Z
解压：tar Zxvf FileName.tar.Z
压缩：tar Zcvf FileName.tar.Z DirName
———————————————
.zip
解压：unzip FileName.zip
压缩：zip -r FileName.zip srcDirName
———————————————
.rar
解压：rar x FileName.rar
压缩：rar a FileName.rar DirName
———————————————
.lha
解压：lha -e FileName.lha
压缩：lha -a FileName.lha FileName
———————————————
.rpm
解包：rpm2cpio FileName.rpm | cpio -div
———————————————
.deb
解包：ar p FileName.deb data.tar.gz | tar zxf -.tar .tgz .tar.gz .tar.Z .tar.bz .tar.bz2 .zip .cpio .rpm .deb .slp .arj .rar .ace .lha .lzh .lzx .lzs .arc .sda .sfx .lnx .zoo .cab
.kar .cpt .pit .sit .sea
解压：sEx x FileName.*
压缩：sEx a FileName.* FileName
sEx只是调用相关程序，本身并无压缩、解压功能，请注意！

实例：压缩服务器上当前目录的内容为xxx.zip文件

zip -r xxx.zip ./*

解压zip文件到当前目录

unzip filename.zip

Linux中zip压缩和unzip解压缩命令详解
1、把/home目录下面的mydata目录压缩为mydata.zip
zip -r mydata.zip mydata #压缩mydata目录
2、把/home目录下面的mydata.zip解压到mydatabak目录里面
unzip mydata.zip -d mydatabak
3、把/home目录下面的abc文件夹和123.txt压缩成为abc123.zip
zip -r abc123.zip abc 123.txt
4、把/home目录下面的wwwroot.zip直接解压到/home目录里面
unzip wwwroot.zip
5、把/home目录下面的abc12.zip、abc23.zip、abc34.zip同时解压到/home目录里面
unzip abc\*.zip
6、查看把/home目录下面的wwwroot.zip里面的内容
unzip -v wwwroot.zip
7、验证/home目录下面的wwwroot.zip是否完整
unzip -t wwwroot.zip
8、把/home目录下面wwwroot.zip里面的所有文件解压到第一级目录
unzip -j wwwroot.zip

主要参数

-c：将解压缩的结果
-l：显示压缩文件内所包含的文件
-p：与-c参数类似，会将解压缩的结果显示到屏幕上，但不会执行任何的转换
-t：检查压缩文件是否正确
-u：与-f参数类似，但是除了更新现有的文件外，也会将压缩文件中的其它文件解压缩到目录中
-v：执行是时显示详细的信息
-z：仅显示压缩文件的备注文字
-a：对文本文件进行必要的字符转换
-b：不要对文本文件进行字符转换
-C：压缩文件中的文件名称区分大小写
-j：不处理压缩文件中原有的目录路径
-L：将压缩文件中的全部文件名改为小写
-M：将输出结果送到more程序处理
-n：解压缩时不要覆盖原有的文件
-o：不必先询问用户，unzip执行后覆盖原有文件
-P：使用zip的密码选项
-q：执行时不显示任何信息
-s：将文件名中的空白字符转换为底线字符
-V：保留VMS的文件版本信息
-X：解压缩时同时回存文件原来的UID/GID


sudo tar -xvf jdk-8u60-linux-64.tar.gz -C /usr/local

linux下播放器  sox,,,madplay python下pygame


c语言 fscanf(fp,"%s",*p)
fprinf(fp,"%s",*p)
remove(filename)
fopen("text.txt","a+")


一、简介

树莓派3（Raspbian系统，下载地址：https://www.raspberrypi.org/downloads/raspbian/），安装JDK8，直接运行:apt-get install openjdk-8-jre 会出现下列错误：

missing `server' JVM at `/usr/lib/jvm/java-8-openjdk-armhf/jre/lib/arm/server/libjvm.so'.
 

二、正常安装

sudo apt-get purge openjdk-8-jre-headless
sudo apt-get install openjdk-8-jre-headless
sudo apt-get install openjdk-8-jre


respeaker 可以 直接安装JDK8  apt-get install openjdk-8-jre 用此条命令可即可

apt-get是老版的命令，apt是新版的命令，apt还包含了apt-get cache等等，用起来更方便。因为apt刚刚出来，所以允许有apt-get和apt共存，以后apt-get就要淘汰了

安卓SDK环境变量配置
export ANDROID_HOME=/home/respeaker/andriod/android-sdk-linux
export PATH=${PATH}:${ANDROID_HOME}/tools
export PATH=${PATH}:${ANDROID_HOME}/platform-tools



相信大家就能够使用了，在这里特别说一下最后的那一条命令就是-update sdk它可以在升级的同时顺便把各种api都下载了，时间充裕，怕麻烦的同学就直接使用 
android update sdk --no-ui 
要么就是在路径后面接update sdk --no-ui 

  

 
Android 安装apk包的五种方式：

1， 通过工具安装：R.P或ES等管理工具，有安装界面。

2，adb install 安装，无安装界面。

3，android market在线安装，无安装界面。

4，直接copy到系统目录/system/app下，无安装界面。此目录下的应用一般是系统自带的系统级程序和常归应用。

5，pm（android 系统自带工具） 命令行安装，无安装界面。4. 使用U盘安装；把apk拷贝到U盘上，然后使用串口或者adb进入命令行； 例如：
     #cd /storage/udisk/
     # pm install 3dijoy_fane.apk 
     卸载时：
     # pm uninstall com.TDiJoy.fane  // 是包名，不是apk



LINUX挂载U盘出现如下情况 可以安装apt-get install nfs-common

mount: wrong fs type, bad option, bad superblock on /dev/sda,
       missing codepage or helper program, or other error
       In some cases useful info is found in syslog - try
       dmesg | tail or so.
linux下列出USB设备  lsusb
在mnt目录下建立一个USB文件夹，然后mount /dev/sda1 /mnt/usb就可以将U盘挂载到linux系统上

anbox安卓模拟器是Linux三大模拟器之一

复制一个文件夹到另外一个文件夹 cp -r /src /dst一个文件夹到另外一个文件夹
移动一个文件夹到另外一个文件夹 mv -r /src /dst
复制一个文件夹的内容到另外一个文件夹  cp -rf  src/. dst/


sudo apt-get purge openjdk-\*  卸载安装的软件


vim ~/.bashrc 在此文件中添加alias ll='ls -l'，然后source ~/.bashrc  可以使用ll来替代ls -l

现在让 Ubuntu 知道 JDK/JRE 的位置

yiibai@ubuntu:~$ sudo update-alternatives --install "/usr/bin/java" "java" "/usr/local/jdk1.8.0_60/bin/java" 1
yiibai@ubuntu:~$ sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/local/jdk1.8.0_60/bin/javac" 1
yiibai@ubuntu:~$ sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/local/jdk1.8.0_60/bin/javaws" 1


告诉 Ubuntu 我们安装的 jdk1.8.0_60 是默认的Java

yiibai@ubuntu:~$ sudo update-alternatives --set java /usr/local/jdk1.8.0_60/bin/java
yiibai@ubuntu:~$ sudo update-alternatives --set javac /usr/local/jdk1.8.0_60/bin/javac
yiibai@ubuntu:~$ sudo update-alternatives --set javaws /usr/local/jdk1.8.0_60/bin/javaws


 sudo update-alternatives --config java  修改系统默认的jdk
 
 
intel X86架构CPU可能实现了多个指令集x86，x86-64，MMX，SSE，SSE2，SSE3，SSSE3 ，而这些指令集中的指令让cpu完成的动作都比较复杂，所以也称为CISC

AMD amd64架构的cpu 兼容了x86指令集还拓增了3D-Now!指令集，用于加强对3D显示的支持。

ARM ARMv1~ARMv7架构的cpu实现了Thumb指令集和ARM指令集。这些指令集中的一条指令让cpu完成的动作都比较简单，所以也称为RISC指令集


du -sh *|sort -n    查看磁盘空间占用情况
df -hl 命令可查询当前硬盘使用情况



如果你要安装的是Chromium（Chromium是开源的，但原生不支持PDF），则更简单一些，直接执行下面两条命令就可以了

$ sudo apt-get update
$ sudo apt-get install chromium chromium-l10n

修改鉴权文件  ~/.avs.json

 readelf -d _snowboydetect.so | grep NEEDED   查看库需要的依赖库


Python会在以下路径中搜索它想要寻找的模块：

1. 程序所在的文件夹
2. 标准库的安装路径
3. 操作系统环境变量PYTHONPATH所包含的路径




