## 安装计划和目标

## 目标

单机虚拟机环境，Teamcenter 服务器端基础和常用模块

### 安装软件列表

- 安装环境和平台软件

| 简写		| 软件名称			| 软件版本 		| 说明 |
| --- 		| --- 	 		 	| -------  		| ---- |
| suse	 	| openSUSE 			| Leap 42.2 		| 操作系统 |
| oracleDB  	| Oracle Database		| 12.1.0.2 		| 数据库 12c |
| jre	  	| Java Runtime Environment	| openJDK 1.8.0_121 	| 仅需要启动tem安装时|
| firefox	| Mozilla Firefox		| 51.1.0.1		| 浏览器 |
| weblogic	| Weblogic			| 12.1.3		| Web java容器部署环境 |

- Teamcenter 模块和版本 

 

### 配置和约定

- root 管理员密码 tcAdmin
- tcAdmin 安装用户密码 tcAdmin
- 软件安装位置
  * oracle  `/opt/oracleDB/product12.1/dbhome_1/`
  * jre suse默认安装位置
  * firefox suse默认安装位置
  * weblogic `/opt/weblogic/`
  * tc `/opt/tc/`


## SUSE 操作系统安装

### 安装准备

- VirutalBOX 虚拟机软件 5.1.14 版本
- openSUSE 安装iso,openSUSE-Leap-42.2-DVD-x86_64.iso。
- 虚拟机配置
  * Name:  SUSE-tc10
  * Base Memory: 4096MB
  * Storage: STAT 60G
  * Network: Internal Network

### 安装过程

- 启动安装
将suse的安装iso 加载到虚拟的光驱.
启动虚拟机。

- 选择 Installation 开始安装
- 安装程序初始化中，完成后点击__Next__
- 网络设置，直接下一步， __Next__
- 不进行选项配置，__Next__
- 磁盘分区设置
  * /dev/sda1   4.00 GiB    swap   swap
  * /dev/sda2   8.00 GiB    BtrFS  /
  * /dev/sda3   10.00 GiB   XFS    /home
  * /dev/sda4   38.00 GiB   XFS    /opt
- 区域和时区设定
  * Regin:  Asia
  * Time Zone: Beijing
- Desktop 默认 KDE 
- Create New Use 创建新用户
  * tcAdmin  密码 tcAdmin
  * 勾选使用该密码作为系统管理员密码
  * 取消勾选自动登录
- 确认安装配置，开始安装
  * Firewall will be disable  关闭防火墙
  * SSH service will be enable 开启 SSH服务
- 安装开始
- 安装完成后，重新启动
默认选择从硬盘启动

### 安装完成的配置

- 以tcAdmin登录
  * 修改hostname：suseTC10

- 更新VirtualBox Guest Additions
  * 安装gcc make kernel-devel
  * 安装VBoxLinuxAdditions.run

```
sudo zypper in gcc make kernel-devel
sudo /mnt/dvd/VBoxLinuxAdditions.run
```
- 添加host到guest虚拟的共享文件夹
  * 在虚拟机设置内添加sharefolder tools 
  * 在虚拟机内新建共享文件夹的挂载位置
  * 在虚拟机内部挂载共享文件夹到指定目录

```
sudo mkdir /mnt/tools
sudo /sbin/mount.vboxsf tools /mnt/tools
```

## Oracle数据库安装

### 安装准备

- 解压缩下载好的OracleDB到host主机的tools共享文件夹内

```
unzip tools/ORACLE/12C/linuxamd64_12102_database_1of2.zip -d ../tools/ORACLE/12C/linuxamd64/
unzip tools/ORACLE/12C/linuxamd64_12102_database_2of2.zip -d ../tools/ORACLE/12C/linuxamd64/
```
- 设置SUSE Linux shell限制


- 


### 安装过程

### 安装完成的配置




## Teamcenter 2-tier 两层服务端安装

### 安装准备

### 安装过程

### 安装完成的配置

## Teamcenter 4-tier 四层服务端安装

### 安装准备

### 安装过程

### 安装完成的配置


## 添加附加的模块功能

### 安装准备

### 安装过程

### 安装完成的配置

## 更多配置和维护工作
