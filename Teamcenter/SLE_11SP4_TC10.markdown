## 安装计划和目标

## 目标

单机虚拟机环境，Teamcenter 服务器端基础和常用模块

### 安装软件列表

- 安装环境和平台软件

| 简写		| 软件名称			| 软件版本 		| 说明 |
| --- 		| --- 	 		 	| -------  		| ---- |
| SLE 		| SUSE Linux Enterprise Server	| 11 Service Pack 4 	| 操作系统 |
| oracleDB  	| Oracle Database		| 12.1.0.2 		| 数据库 12c |
| jdk		| Java SE Development Kit 	| jdk 7u80 		| java 环境|
| firefox	| Mozilla Firefox		| 31.7.0		| 浏览器 |
| weblogic	| Weblogic			| 12.1.3		| Web java容器部署环境 |

- Teamcenter 模块和版本 

 

### 配置和约定

- root 管理员密码 tcAdmin
- tcAdmin 安装用户密码 tcAdmin
- 软件安装位置
  * oracle  `/usr/oracleDB/product12.1/dbhome_1/`
  * jre suse默认安装位置
  * firefox suse默认安装位置
  * weblogic `/usr/weblogic/`
  * tc `/usr/tc/`

- oracle 安装用户 oracle 密码 tcAdmin

## SUSE 操作系统安装

### 安装准备

- VirutalBOX 虚拟机软件 5.1.14 版本
- SLE  安装iso,SLES-11-SP4-DVD-x86_64-GM-DVD1.iso,SLES-11-SP4-DVD-x86_64-GM-DVD2.iso。
- 虚拟机配置
  * Name: SLE_11SP4_TC10 
  * Base Memory:8192MB 
  * Storage: STAT 128G
  * Network: Host-only network

### 安装过程

- 启动安装
将SLE的安装iso 加载到虚拟的光驱.
启动虚拟机。

- 选择 Installation 开始安装
- 默认 English(US), 勾选`I Agree to the License Terms.` __Next__
- 安装程序初始化中，完成后点击__Next__
- Media Check (usrional)
- Select Mode
  * 默认 New Installation
- 区域和时区设定
  * Regin:  Asia
  * Time Zone: Beijing
- Choose Scenario
  * 默认 Physical Machine
- 确认安装配置，开始安装
  * 默认分区只设置了swap和root
- 安装开始
- 安装完成后，重新启动
默认选择从硬盘启动
- 开始配置
- 设置root管理员的password。`tcAdmin`
- Hostname:`SLE11SP4TC10`
- 关闭防火墙(正式系统需要配置好)
- 开启SSH服务，可以用ssh远程访问
- 不测试互联网连接
- 默认网络服务配置
  * 默认的CA 管理
  * 不配置LDAP服务
- 用户认证模式
  * 默认的Local(/etc/passwd)
- 新建本地用户
  * Username:tcAdmin/tcAdmin
- 硬件确认
- 安装完成


### 安装完成的配置

- 以tcAdmin登录

- 更新VirtualBox Guest Additions
  * 安装gcc make kernel-devel
  * 安装VBoxLinuxAdditions.run

```
sudo zypper in gcc make kernel-devel kernel-source
sudo /mnt/dvd/VBoxLinuxAdditions.run
```
- 添加host到guest虚拟的共享文件夹
  * 在虚拟机设置内添加sharefolder tools 
  * 在虚拟机内新建共享文件夹的挂载位置
  * 在虚拟机内部挂载共享文件夹到指定目录

```
sudo mkdir /home/tcAdmin/tools
sudo /sbin/mount.vboxsf tools /mnt/tools
```

- 虚拟机快照备份

## Oracle数据库安装

- [Oracle 12c Database Quick Installation Guide](https://docs.oracle.com/database/121/LTDQI/toc.htm#BABDHHDI)

- [Database Installation Guide](https://docs.oracle.com/database/121/LADBI/pre_install.htm#LADBI222)

### 安装准备

- 解压缩下载好的OracleDB到host主机的tools共享文件夹内

```
unzip tools/ORACLE/12C/linuxamd64_12102_database_1of2.zip -d ../tools/ORACLE/12C/linuxamd64/
unzip tools/ORACLE/12C/linuxamd64_12102_database_2of2.zip -d ../tools/ORACLE/12C/linuxamd64/
```


- packages
  * 需要安装的要求
  * 实际安装的版本

```
SUSE 11

The following packages (or later versions) must be installed:

binutils-2.21.1-0.7.25
gcc-4.3-62.198
gcc-c++-4.3-62.198 
glibc-2.11.3-17.31.1
glibc-devel-2.11.3-17.31.1
ksh-93u-0.6.1
libaio-0.3.109-0.1.46
libaio-devel-0.3.109-0.1.46
libcap1-1.10-6.10
libstdc++33-3.3.3-11.9
libstdc++33-32bit-3.3.3-11.9
libstdc++43-devel-4.3.4_20091019-0.22.17
libstdc++46-4.6.1_20110701-0.13.9
libstdc++-devel-4.3
libgcc46-4.6.1_20110701-0.13.9
make-3.81
sysstat-8.1.5-7.32.1
xorg-x11-libs-32bit-7.4
xorg-x11-libs-7.4
xorg-x11-libX11-32bit-7.4
xorg-x11-libX11-7.4
xorg-x11-libXau-32bit-7.4
xorg-x11-libXau-7.4
xorg-x11-libxcb-32bit-7.4
xorg-x11-libxcb-7.4
xorg-x11-libXext-32bit-7.4
xorg-x11-libXext-7.4
```
```
SUSE 11SP4

The following packages has installed:

binutils-2.24-3.62
gcc-4.3-62.200.2
gcc-c++-4.3-62.200.2
glibc-2.11.3-17.84.1
glibc-devel-2.11.3-17.84.1
ksh-93u-0.26.1
libiao-0.3.109-0.1.46
libaio-devel-0.3.109-0.1.46
libcap1-1.10-6.10
libstdc++33-3.3.3-11.9
libstdc++33-32bit-3.3.3-11.9
libstdc++43-devel-4.3.4_20091019-0.37.30
libstdc++46-4.6.9-0.13.22
libgcc46-4.6.9-0.13.22
make-3.81-128.20
sysstat-8.1.5-7.50.25
xorg-x11-libs-32bit-7.4-8.26.44.1
xorg-x11-libs-7.4.8.26.44.1
xorg-x11-libX11-32bit-7.4-5.11.11.7
xorg-x11-libX11-7.4.5.11.11.7
xorg-x11-libXau-32bit-7.4-1.15
xorg-x11-libXau-7.4-1.15
xorg-x11-libXcb-32bit-7.4-1.29.1
xorg-x11-libXcb-7.4-1.29.1
xorg-x11-libXext-32bit-7.4-1.18.16
xorg-x11-libXext-7.4-1.18.16
```
```
查看packages安装的版本
sudo rpm -qa |grep sysstat

如果没有返回结果显示版本则进行安装
sudo zypper in sysstat
```
- JDK 7u80
  * JDK [下载地址](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html#jdk-7u80-oth-JPR)
  * Java SE Development Kit 7u80
    + 勾选`Accept License Agreement`
    + 选择下载Linux x64 jdk-7u80-linux-x64.rpm
    + 需要登录oracle的注册用户账户
  * 安装jdk
  * 确认java 版本

```
sudo rpm -Uvh jdk-7u80-linux-x64.rpm
```
```
java -version

//返回java正确的版本即可
```

- 创建快照备份
  * 停机创建快照，在oracle创建相应的组和用户前
- 创建Oracle需要的用户组
  * The Oracle Inventory group (typically, __oinstall__)
  * The OSDBA group (typically, __dba__)
  * The Oracle software owner (typically, __oracle__)
  * The OSOPER group (usrional. Typically, __oper__)
  * 确认oinstall 组是否有 `less /etc/oraInst.loc`
  * 确认dba 组是否有`grep dba /etc/group`
  * 创建 oinstall 和 dba 组 `sudo /usr/sbin/groupadd oinstall` `sudo  /usr/sbin/groupadd dba`
  * 确认 oracle 用户是否存在 `id oracle`, 及是否是正确的组。主要的组应该是 oinstall , 同时次要组是 dba 。
  * 创建 oracle 用户或者调整到正确的组。
    + 如果存在 oracle 用户，`sudo /usr/sbin/usermod -g oinstall -G dba oracle`
    + 创建 oracle 用户， `sudo /usr/sbin/useradd -g oinstall -G dba oracle`
  * 设置 oracle 用户的密码 `sudo passwd oracle`   tcAdmin


- 查看和确认SLE Linux 内核参数和资源限制
  * 需要设置的内核参数大于等于最小值
  * 查看内核参数的方式
  * 修改设置参数的方式

| Parameter 参数名 	| Minimum Value 最小值 		| File 文件 		|
| ------------- 	| --------------		| --------		|
| semmsl		| 250 				| /proc/sys/kernel/sem	|
| semmns		| 32000				| 			|
| semopm		| 100				| 			|
| semmni		| 128				|			|
| --------------------------||
| shmall		| 40% 物理内存			| /proc/sys/kernel/shmall|
| shmmax		| 一半的物理内存		| /proc/sys/kernel/shmmax|
| shmmni		| 4096				| /proc/sys/kernel/shmmni|
| panic_on_oops		| 1				| /proc/sys/kernel/panic_on_oops|
| file-max		| 6815744			| /proc/sys/fs/file-max |
| ip_local_port_range	| Minimum: 9000   Maximum: 65500| /proc/sys/net/ipv4/ip_local_port_range|
| rmem_default		| 262144			| /proc/sys/net/core/rmem_default|
| rmem_max		| 4194304			| /proc/sys/net/core/rmem_max|
| wmem_default		| 262144			| /proc/sys/net/core/wmem_default|
| wmem_max		| 1048576			| /proc/sys/net/core/wmem_max|
| aio-max-nr		| 1048576			| /proc/sys/fs/aio-max-nr|

| Parameter 参数	| Command 查看命令	|
| --------------	| --------		|
| semmsl, semmns, semopm, semmni| /sbin/sysctl -a \| grep sem |
| shmall, shmmax, shmmni 	| /sbin/sysctl -a \| grep shm |
| file-max			| /sbin/sysctl -a \| grep file-max |
| ip_local_port_range 		| /sbin/sysctl -a \| grep ip_local_port_range |
| rmem_default			| /sbin/sysctl -a \| grep rmem_default |
| rmem_max			| /sbin/sysctl -a \| grep rmem_max	|
| wmem_default			| /sbin/sysctl -a \| grep wmem_default |
| wmem_max			| /sbin/sysctl -a \| grep wmem_max	|

| Parameter 参数 	| 实际虚拟机查看结果数值|  需要调整 	|
| -------- 		| ------ 		| --- 		|
| semmsl		| 250			|   N		|	
| semmns		| 256000		|   N		|
| semopm		| 32			|   Y = 100	|
| semmni		| 1024			|   N		|
| shmall		| 1152921504606846720	|		| 
| shmmax		| 18446744073709551615 	|		|
| shmmni		| 4096 			|   N		|
| file-max		| 794484		|   Y = 6815744	|
| ip_local_port_range	| 32768  61000 		| Y= 9000 65500	|
| rmem_default		| 126976 		| Y= 262144 	|
| rmem_max		| 131071		| Y= 4194304	|
| wmem_default		| 126976 		| Y= 262144	|
| wmem_max		| 131071 		| Y= 1048576	|
| aio-max-nr		| 65536			| Y= 1048576	|

- 设置参数的方法
  * 新建 `/etc/sysctl.conf` 文件
  * 设置启动时加载该文件  `/sbin/chkconfig boot.sysctl.on`
  * 更新并确认当前系统内的参数配置 `/sbin/sysctl -p` 更改参数配置后，记得加载
  * 设置oinstall组创建共享内存段的权限
    + 查看和确认oinstall组的GID `cat /etc/group`
    + 添加 oinstall GID 到配置文件 `echo 1000 > /proc/sys/vm/hugetlb_shm_group`
    + 添加`vm.hugetlb_shm_group=1000`到`/etc/sysctl.conf`，完成后加载更新并确认

```
# /etc/sysctl.conf
fs.aio-max-nr = 1048576
fs.file-max = 6815744
kernel.sem = 250 256000 100 1024
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048586
vm.hugetlb_shm_group = 1000
```

- 确认安装用户 oracle 的资源限制
  * 安装用户资源限制建议的范围
  * 实际查询系统内的数值 以 安装用户 oracle 登录, 需要查询确认每个安装用户的限制
  * 调整更新设置的方式 `/etc/security/limits.conf` 和 `/etc/pam.d/login`

| Shell资源限制 | 资源		| 软限制(KB)	| 硬限制(KB)	|
| -----		| -----		| --------	| -----		|
| 打开文件数 	| nofile	| 至少 1024	| 至少 65536	|
| 单用户活动进程| nproc		| 至少 2047	| 至少 16384	|
| 进程栈段大小	| stack		| 至少 10240	| 至少 10240～32768 |
| 最大锁定内存	| memlock	| 90% 当前内存	| 90% 当前内存	| 

| Shell资源限制 | 查询命令	| 软限制(KB)	| 硬限制(KB)	|
| -----		| -----		| --------	| -----		|
| 文件数	| ulimit -Sn \r ulimit -Hn	| 1024	| 8192	|
| 进程		| ulimit -Su \r ulimit -Hu	| 62884	| 62884	|
| 内存段	| ulimit -Ss \r ulimit -Hs	| 8192 	| unlimited | 


```
# /etc/security/limits.conf 添加
oracle	hard	nofile	65536
oracle 	soft 	stack	10240
```

```
# /etc/pam.d/login 添加
session required /lib/security/pam_limits.so
```
__oracle用户退出并重新登录，使配置起效__


- 创建需要的文件夹, 包括`Oracle base`和`Oracle data file`，并设置正确的用户、组和权限

```
mkdir -p /usr/oracleDB/
chown -R oracle:oinstall /usr/oracleDB/
chmod -R 755 /usr/oracleDB/
mkdir -p /usr/oraInventory/
chown -R oracle:oinstall /usr/oraInventory/
chmod -R 755 /usr/oraInventory/
```

- 配置 Oracle 软件用户的环境变量
  * 确认X窗口环境可以在当前执行安装的环境启动查看
  * 确认切换到 oracle 安装用户
  * 确认设置oracle用户的环境变量`TMP=/tmp`和`TMPDIR=/tmp`
  * 确认`/tmp`磁盘空间大于400MB以上
  * 确认oracle 用户的umask是`0022`.`umask`
  * 确认当前系统内没有 `ORACLE_HOME`、`ORACLE_BASE`、`ORACLE_SID`、`TNS_ADMIN`环境变量
  * 查看`echo $PATH`环境变量，确认`$ORACLE_HOME/bin`不在`$PATH`环境变量内.

```
unset ORACLE_HOME
unset ORACLE_BASE
unset ORACLE_SID
unset TNS_ADMIN
```
```
# 查看环境变量
env |less
```
- 确认第一步解压缩好的oracleDB安装文件夹已经挂载好位置
  * 第一步解压好的 oracleDB 安装文件夹在 vbox 的虚拟机共享文件夹
  * 已经将共享文件夹挂载到 tcAdmin 的 home 目录下
  * 可以设置软连接，映射链接到 oracle 的 home 目录下
  * 查看确认 oracleDB 的安装介质有读和执行的权限

```
# 软链接
ln -s /home/tcAdmin/tools /home/oracle/tools
```

### 安装过程

- 启动安装程序

```
# 远程 ssh -X oracle@192.168.56.101 登录可以启动OUI的界面
cd /home/oracle/tools/ORACLE/12C/linuxamd64/database
./runInstaller

```

- 安装过程
  * __取消勾选__`I wish to receive security updates via My Oracle Support.` __Next__ 选择 `Yes` 保持.
  * __更改选择__ `Install database software only`. __Next__
  * 默认选择 `Single instance database installation`. __Next__
  * __选择添加__ `Simplified Chinese` , 保留默认的 `English`. __Next__
  * 默认选择 `Enterprise Edtion`. __Next__
  * __更改__ `Oracle base:`位置到 `/usr/oracleDB`, `Software location`会自动更新到`/usr/oracleDB/product/12.1.0/dbhome_1`. __Next__
  * 默认 `Inventory Directory:` 为 `/usr/oraInventory`. __Next__
  * __更改__ `Database Operator(OSOPER) group (Optional):`为`dba`组. __Next__
  * 检查结果有不符合的packages时，重新在系统内安装需要的包, 安装好后，重新运行`Check Again`.
  * 检查结果，还有Swap Size不符合，OS Kernel Parameters 是Warning 可以修复。
  * 勾选 `Ignore All`. __Next__ 确认继续。
  * Summary 汇总确认。开始 `Install`.
  * 安装进行中
  * 到95%时，提示需要以root用户执行2个脚本。
  * 执行完脚本，点击`ok`.
  * 安装成功，点击 `Close`
  * 安装日志为：`usr/oraInventory/logs/installActions2017-02-16_05-36-10PM.log`

```
/usr/oraInventor/orainstRoot.sh     		# 对oraInventor执行权限的修改和组的修改
/usr/oracleDB/product/12.1.0/dbhome_1/root.sh   # 添加环境变量，添加执行文件到`local/bin`目录 
```

- 虚拟机关机，快照备份

### 安装完成的配置

- 添加设置环境变量，在/etc/profile内添加
  
```
export ORACLE_HOME=/usr/oracleDB/product/12.1.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH
```

- 配置监听服务
  * 启动监听界面 `netca`
  * Listener configuration
  * Add
  * Listener name: LISTENER
  * 默认TCP
  * 默认端口 1521
  * 不配置另一个
  * 完成，finish
  * 正常启动会看到以下的结果
```
Oracle Net Service Configuration:
Configuration Listener:LISTENER
Listener configuration complete.
Oracle Net Listener Startup:
    Running Listener Control:
      /usr/oracleDB/product/12.1.0/dbhome_1/bin/lsnrctl start LISTENER
    Listener Control complete.
    Listener started successfully.
```

## Oracle Instance 数据库实例创建

- 准备 Teamcenter 的数据库创建模板
  * 从TC10.1的linux版本的安装包解压缩。`unzip Tc10.1.0_lnx64_1_of_2.zip & unzip Tc10.1.0_lnx64_2_of_2.zip`
  * 从tc安装包内复制数据库创建模板到oracle创建数据库模板的文件夹内。
```
cp tc/db_scripts/oracle/* /usr/oracleDB/product/12.1.0/dbhome_1/assistants/dbca/templates/
```

- 用dbca创建数据库模板
// 发现TC10支持的数据库平台是11gr2 ，没有写支持12c

- dbaca创建数据库
  * 以oracle用户登录启动dbca
  * 创建数据库`Create Database`
  * 高级模式 `Advanced Mode`
  * 选择创建的模板`Teamcenter Oracle11g`, 模板不匹配，不能创建。(tc10自带的模板，适应oracle11g.如果要安装tc11.2，需要用tc11.2的创建数据库模板。继续尝试，先创建通用数据库，然后在tem安装时，重新创建数据库)
  * 选择定制数据库，`Custom Database`
  * 设定数据库名称即SID。`Global Database Name: oracle12c`和默认自动`SID:oracle12c`
  * 默认的EM端口
  * 使用相同的管理员密码.`Use the Same Administrative Password for All Accounts.` Password `oracle12c`
  * 确认监听端口，及监听状态是已经启动`Status:Up`
  * 数据库存储使用文件系统，保持默认的选择。
  * 数据库组件确认，保持默认
  * 初始化参数设定：内存、块大小和进程数、字符集、连接模式
    + 内存默认，最大调用系统40%的内存。
    + 块大小，默认8192字节。进程数默认300. 生产系统需要调大到1500以上，看服务器的实际负载.
    + 字符集，多种混合环境使用`Use Unicode(AL32UTF8)`.多种混合环境，包括多种服务器操作系统，多种语言环境。单一中文Windows环境使用`ZHS16GBK`
    + 连接模式，默认，`Dedicated Server Mode`
  * 创建数据库`Create Database`
  * `Finish`，开始创建数据库。

```
ssh -X oracle@192.168.56.101
dbca
```

## Teamcenter 2-tier 两层服务端安装

### 安装准备

- 创建tc安装文件夹目录并授予用户tcAdmin权限

```
sudo mkdir /usr/Siemens
chown -R tcAdmin /usr/Siemens
```

- 解压缩tc10.1的安装包到/tmp文件夹内

```
mkdir /tmp/tc10.1
unzip ~/tools/TC/install-media/10.1.0/Tc10.1.0_lnx64_1_of_2.zip -d /tmp/tc10.1/
unzip ~/tools/TC/install-media/10.1.0/Tc10.1.0_lnx64_2_of_2.zip -d /tmp/tc10.1/

mkdir /tmp/tc10.1otw
unzip ~/tools/TC/install-media/10.1.0/Tc10.1.0_otw.zip -d /tmp/tc10.1otw/
```

- SPLM License server 授权软件服务安装和授权文件配置. 没有安装好License服务，不能正常完成TC的安装。
  * 解压缩从GTAC下载的最新版 SPLM license 软件。
  * suse和radhat安装需要`LSB 4.0`. 通过`rpm -qa lsb`可以查看到安装的版本。
  * 准备好license文件,TC10适用的授权文件, 重命名为tc10.lic。修改SERVER行为`SERVER SLE11SP4TC10 ANY 28000`
  * 给`SPLMLicenseServer_v8.2.2_linux_setup.bin` 添加可执行权限。`chmod +x SPLMLicenseServer_v8.2.2_linux_setup.bin`
  * 以命令行方式启动安装.`sudo ./SPLMLicenseServer_v8.2.2_linux_setup.bin -i console` 需要root权限.
    + 选择安装语言，2
    + 回车继续安装
    + 保持默认的安装位置`/usr/Siemens/PLMLicenseServer`
    + 输入完整的license文件的路径地址。`/usr/Siemens/tc10.lic`
    + 输入启动license服务的用户名`tcAdmin`
    + 确认信息，回车继续。
    + 完成安装，回车退出。
  * 查看license服务情况`./splmld_cntl status`. 启动、停止、重启分别是`start, stop, restart`.
  * 查看license使用情况。`./lmutil lmstat -a`. lmutil还有其它使用方式，用`./lmutil -h`查看。

### 安装过程

- 启动安装, 以指定jre位置的方式，启动tem安装

```
./tem.sh -jre /usr/java/jdk1.7.0_80/jre/

```

- 选择安装过程语言 `English`
- 选择`Install`, 开始安装
- 更改或者保持默认的配置ID
- Solutions解决方案选择`Corporate Server`, `Rich Client 2-tier`, `Business Modeler IDE`
- Features功能模块选择
  * Teamcenter Foundation
  * Teamcenter Rich Client 2-tier
  * Business Modeler IDE 2-tier
  * 默认会有勾选 `File Management-->FMS Server Cache`
  * Installation Directory 安装位置 `/usr/Siemens/Teamcenter10`
- FSC 保持默认
  * FSC ID: `FSC_SLE11SP4TC10_tcAdmin`
  * Port：4544
  * 默认勾选为master
  * 点击`Advanced...`, 可以修改FSC Cache的存储位置，Proxy代理， FCC默认的配置（比如将FCC的缓存更改为8000MB), volume卷配置，外部站点等。
- 操作系统用户的密码
- Foundation安装的类型
  * Create and populate database, create new data directory. 创建并填充数据库，创建新的数据文件目录。没有创建数据库时，选择这个。
  * Populdate database, create new data directory. 已经用模板创建了数据库的时候，选择这个。填充数据库，并创建数据文件目录。
  * Create new data directory using existing populated database. 创建新的数据文件目录，并使用已有填充的数据库。
  * Use populated database and existing data directory. 使用已有的数据库和数据文件目录。
- Foundaton Database. 数据库基础。
  * 选择数据库服务，Oracle
  * Host，数据库服务机器名，默认SLE11SP4TC10
  * Service: oracle12c. 服务名
  * Port: 1521. 端口
  * User: 新建的数据库用户名 infodba. 密码和确认密码。infodba
  * System User：system. 数据库的系统用户名，及密码。
  * 数据库的路径。`/usr/oracleDB/product/12.1.0/dbhome_1/`
- Volume Information
  * Name: volume 卷存储的名称
  * Directory: `/usr/Siemens/volume` , 卷存储的目录。
- Foundation Settings
  * 临时传输卷的目录文件夹位置，保持默认。
  * 默认勾选创建 服务端缓存和客户端缓存
- Flex License Client
  * 点击Add 添加 `28000@SLE11SP4TC10`
- Teamcenter Administrative User，默认的TC管理员用户,infodba
- 默认的密码文件夹
- FCC，使用新的FCC
- FCC Parents，即FSC的地址，确认正确即可。
- TcServer Character Encoding Settings。服务器端字符集。选择UTF8.要和数据库保持一致。
- 2-tier server settings. 2层服务器端设置。
  * TC_DATA的文件夹目录，和连接的名称。
  * 点击 Advanced 更改 Activation Mode 为 PER_CLIENT。
- 不安装Help文件
- 可选，设定JDK的路径`/usr/java/jdk1.7.0_80`
- Business Modeler IDE Client. BMIDE的模板，默认只有`Teamcenter Foundation(foundation)`
- 确认安装信息，Start开始安装
- Show Details可以查看执行情况。
- 安装完成，提示有环境变量的变化，需要重新登录以是的改变起效。

### 安装完成的配置

- 以非root用户安装完成后，需要执行root权限脚本
  * 在TC_ROOT/instal目录下
  * root_post_tasks_id.ksh
```
sudo ./root_post_tasks_1703061520.ksh
```
- 启动2层胖客户端确认
```
tcAdmin@SLE11SP4TC10:/usr/Siemens/Teamcenter10/portal> ./start_portal 
```
- 创建1个dataset，并上传本地文件。在查看内能够看到预览。确认安装正常。

- 创建快照备份

## Teamcenter 4-tier 四层服务端安装

### 安装准备

### 安装过程

### 安装完成的配置


## 添加附加的模块功能

### 安装准备

### 安装过程

### 安装完成的配置

## 更多配置和维护工作
