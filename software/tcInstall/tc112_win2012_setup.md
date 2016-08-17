### 平台安装准备

- 操作系统支持[TC11.2支持的操作系统][]
    - 服务器端 [win2012操作系统安装]
    - 客户端
    - windows 注意事项
        - ```C:\Temp```文件夹必须存在，并且[对全部的用户获取完整权限][]
	- 在 windows服务器和win7, [关闭windows_UAC_功能]
	- 停止 Windows TCP scaling 功能。以管理员，用命令行根据，执行以下命令，返回"OK":
``` netsh interface tcp set global autotuninglevel=disabled ```
	- 如果使用的是非操作系统语言，为了保证必要的字体显示，必须安装和启用Multilingual User Interface (MUI) pack包。

- 数据库
    - 支持的数据库有 IBM DB2， Oracle，Microsoft SQL Server
    - [win2012安装oracle12c][]

- JAVA 运行环境
    - 下载和安装JRE环境
    - 设置JRE64_HOME的环境变量 安装完成后，TEM不再需要该变量
    - 其它设置jre的方式
	- 设置JRE_HOME环境变量指向合适的64位 Java JRE
	- 启动 TEM 时添加 -jre 的参数
	``` tem -jre JRE-path ```
	例如：
	``` tem -jre c:\apps\jre1.7 ```

- Web 浏览器
    - 需要Web浏览器的情况
        - 在线帮助，，瘦客户端，，OTW安装。
    - 支持的浏览器
	- Windows：IE 或者 火狐 Firefox
	- Linux：火狐 Firefox
	- Mac: Apple Safari

- Web 层支持
    - Java EE web 层
	- JRE 环境
> 安装JDK1.7.0_80 WIN64位

- J2EE应用服务器
- .Net web 层
    - 安装 IIS
    - 安装 .NET framework

- Web server
- 其它第三方软件
- 解压缩TC安装包zip包到 同一个文件夹内

