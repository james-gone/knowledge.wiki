## 常用的linux命令

### 建立软件链接

通过对已有的命令，位置等建立软链接的方式，快速的启动或者关联到目标。

- 在`$HOME/bin`下. 在bin目录下新建的自定义可执行脚本也可以。

```
ln -s /usr/bin/gnome-terminal ter
```


### 建立命令的别名

通过在`.bashrc`文件内添加命令的别名，设定带选项的命令。

添加完成后，需要加载`source .bashrc`

如果在`/et/profile`内设定就是对所以用户起效。

- 设定`alias lh="ls -h"`

### 挂载局域网内的windows共享文件夹

在home下新建文件夹`228`。将共享文件夹挂载到这个228文件夹。

```
mkdir 228
sudo mount -t cifs -o username='admin',password='admin' //192.168.1.228/software2 228
```



### 压缩和解压缩

tar.gz 的包
```
tar -zcvf /home/xahot.tar.gz /xahot
tar -zcvf ##打包后生成的文件名全路径 要打包的目录
```

zip 压缩当前的文件夹。unzip 是解压缩
```
zip -r ./xahot.zip ./*  ###-r表示递归
```
