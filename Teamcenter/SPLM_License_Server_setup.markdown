## SPLM License Server setup on SLE

- SPLM License server 授权软件服务安装和授权文件配置. 没有安装好License服务，不能正常完成TC的安装。

* 解压缩从GTAC下载的最新版 SPLM license 软件。
* suse和radhat安装需要`LSB 4.0`. 通过`rpm -qa lsb`可以查看到安装的版本。
* 准备好license文件,TC10适用的授权文件, 重命名为tc10.lic。修改SERVER行为`SERVER SLE11SP4TC10 ANY     28000`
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
