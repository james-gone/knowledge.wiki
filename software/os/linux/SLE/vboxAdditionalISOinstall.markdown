## 安装 VBoxLinuxAdditions 虚拟机增强工具

### 准备工作

- 安装需要依赖的包，gcc，make，kernel-devel，kernel-source

```
sudo zypper in gcc make kernel-devel kernel-source
```

- SLE 的repositoris 的修改
  * 配置文件的位置 `/etc/zypp/repo.d`
  * 可以修改当前配置文件的地址到挂载dvd-iso的位置。下面的例子是，将光驱挂载到了dvd文件夹内。

```
baseurl=file:///home/james/dvd
```

### 执行安装命令

- 执行安装, 是将VBoxAdditions的增强iso装进虚拟机光驱，并挂载在dvd1文件夹。

```
sudo dvd1/VBoxLinuxAdditions.run
```

- 正常执行完成，需要X window重启一次。退出，重新登录即可。

- 如果安装不成功，会提示查看log日志。`/var/log/VBoxGuestAdditions.log`



### 挂载 host 共享的文件夹

- 在VBox主机配置设置共享文件夹

- 在虚拟机内home下新建挂载的位置文件夹

```
mkdir jamesHost
```
- 将vobx共享james挂载到目标文件夹jamesHost

```
sudo /sbin/mount.vboxsf james jamesHost
```

