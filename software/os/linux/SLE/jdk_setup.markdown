## SLE jdk setup

JDK [下载地址](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html#jdk-7u80-ot    h-JPR)

Java SE Development Kit 7u80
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

