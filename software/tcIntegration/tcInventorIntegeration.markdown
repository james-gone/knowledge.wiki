### Inventor集成

#### 安装准备

- 安装介质准备
    - TCAI-10.5支持的 tc版本是 tc9.1.x和tc10.1.x
- 安装环境
    - 单机win7 64位
        - Inventor2016 win7 64位

#### 服务器端安装

- Inventor集成 tcai-10.5服务器端安装
    - 运行 tcai105_server.msi
    - Next
    - 选择安装目录 ```c:\Siemens\Tcai_Server\``` **Next**
    - 选择TC_DATA目录
    - Install
    - Finish
- 运行TEM添加TCAI模板
    - 启动TEM
    - 选择配置管理
    - 维护已有的配置添加移除模块功能
    - Feature --浏览到TCAI_SERVER安装目录，选择 TCAI10.5_TC10.1_BMIDE_Template\feature_tcai.xml
    - 在Extensions 勾选 Teamcenter Integration with Autodesk Inventor 10.5
    - infodba/infodba
    - 模板确认
    - start
    - 安装成功 close

#### 客户端安装

> 客户端安装前，需要先至少启动1次 Inventor

- 以管理员登录，运行 Tcai105_client.msi
    - Next
    - 输入安装目录
    - 输入客户端TC_ROOT目录
    - 设置语言和配置文件目录
    - Install
    - Finish

#### TCAI安装后处理

- 配置连接到Teamcenter
    - TCAI2APP_UTF-8.PAR 适用于单个登录的windows用户
![](https://github.com/james-gone/knowledge/blob/master/images/tcai-edit-connection.png)
![](https://github.com/james-gone/knowledge/blob/master/images/tcai105-2.PNG)
- 添加2层连接方式 corbaloc:iiop:localhost:<portnumber>/<servername>

```TC_SERVER_NAME corbaloc:iiop:localhost:1572/TcServer1/
TC_SERVER_TITLE 2tier```

#### TCAI105使用

- 初始界面，登录前
![](https://github.com/james-gone/knowledge/blob/master/images/tcai105-1.PNG)
- 登录成功后 未打开本地的零件时
![](https://github.com/james-gone/knowledge/blob/master/images/tcai105-3.PNG)
- 登录成功后 打开一个本地的零件时
![](https://github.com/james-gone/knowledge/blob/master/images/tcai105-4.PNG)
- 初始保存界面，已经点击了指派ID后。
![](https://github.com/james-gone/knowledge/blob/master/images/tcai105-5.PNG)
- 初次保存进系统后，同步生成jt轻量化文件。
![](https://github.com/james-gone/knowledge/blob/master/images/tcai105-6.PNG)


