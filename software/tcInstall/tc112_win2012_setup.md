### 平台安装准备

- 操作系统支持[TC11.2支持的操作系统][]
    - 服务器端 [win2012操作系统安装][]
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
	``` 安装JDK1.7.0_80 WIN64位```

- J2EE应用服务器
- dotNet web 层
    - 安装 IIS
    - 安装 dotNET framework

- Web server
- 其它第三方软件
- 解压缩TC安装包zip包到 同一个文件夹内

### TC开始安装

- 创建TC管理员，操作系统用户，需要操作系统管理员权限

#### 创建数据库实例

- 复制数据库创建脚本模板到oracle模板目录
``` from d:\tc11.2\tc\db_scripts\oracle\*.* to d:\oracle\product\12.1.0\dbhome_1\assistants\dbca\templates\ ```
- 以 **管理员权限** 运行 ```dbca```
    - Create Database Next
    - Advanced Mode Next
    - Select a template   
      **Teamcenter Oracle** 
    - Golbal Database Name:和 SID Next  
      **tc11**
    - 配置数据库的EM端口 默认5500 Next
    - Use the Same Administrative Password for All Accounts  
    	``` Password:James@2012 ```
    	``` Oracle Home User Password:****2012* ```
    - 勾选当前的监听 Next
    - 默认 选择 File System Next
    - Database Options Next
    - 初始化参数 字符集页面，Character Sets Next    
      **Use Unicode(AL32UTF8)**   
      Default Language:**Simplified Chinese**  
      Default Territory:**China**
    - 默认勾选 Create Database Next
    - 创建汇总页 Finish
    - 安装成功 close

#### TC安装前准备

- 获取license文件
- 安装license服务
    - V6.4.3_WIN64在win2012 启动错误 ZeroGu6: Windows DLL failed to load
    - 下载新版本的V7.2.0.7 正常安装完成，在查看状态时停止响应有1分钟，但不影响结果。
    - Set the TCP_NODELAY environment variable to 1 on the licensing server host. This helps optimize logon time when launching Teamcenter.


#### 运行TEM开始安装协同服务，以管理员权限

- 以管理员身份运行 ``` tem.bat -jre d:\Java\jre7 ```
- 选择安装语言，默认English
- 选择部署方式 Teamcenter Next
- 安装/升级 选项 选择 Install
- Media Locations Next
- 配置 默认 Next
- Solutions 解决方案 勾选 Corporate Server
- Features 功能模块选择
    - mcenter Foundation
    - Business Modeler IDE 2-tier
    - Java EE Based Server Manager
    - Server Enhancements-->FMS Server Cache
    - Server Enhancements-->Fie Management --> FMS Server Cache
    - Extensions --> Teamcenter Integration for NX --> NX Part Family Classification Integration
    - Extensions --> Teamcenter Integration for NX --> NX Foundation
    - Install Directory 安装目录文件夹 ```d:\Siemens\Teamcenter11``` Next
- JDK ```D:\Java\jdk1.7.0_80``` Next
- BMIDE 模板 添加 NX Foundation(nxOtcin) Next
- FSC 保持默认 Next
- 操作系统管理员密码 ****2012 *Next
- Foundation 安装类型   
1-创建和填充数据库 2-添加数据库，创建新的数据目录文件夹 3-创建数据文件夹使用已经填充的数据库 4-使用已有的数据库和数据文件夹
    - 选择2-填充数据库，创建数据文件目录 Next
- 数据库基础
    - 数据库服务器 选择 oracle
    - Host: ```jamesWIN2012```
    - Service:```tc11```
    - Port:```1521```
    - User:```infodba```
    - Password:```*******```
    - Data Directory：数据目录 ```d:\Siemens\tcdata``` Next
- Volume Information
    - Name volume
    - Directory: ```d:\Siemens\volume``` Next
- Foundation Settings
    - Windows 临时卷缓存目录 ```d:\Temp\transientVolume_infodba``` Next
- Flex license client 添加```28000@jamesWIN2012``` Next
- TC 管理员用户 infodba Next
- Password Security 默认 Next
- 字符集 UTF8 Next
- MUX Multiplexing Proxy 默认 Next
- pool_server Server Host:```jamesWIN2012``` 其它默认 Next
- Server Manager TreeCache 添加 ```localhost:17810``` Next
- 2-tier server 默认 Next
- FCC 默认 Next
- FCC Parents 默认 Next
- 数据库模板汇总 tc foundation 和 NX Foundation Next
- Confirmation Start
- 安装完成 close

#### 下一步

- [TC11-4层服务安装][]
- [Inventor集成][]
- [Solidworks集成][]
- **[TC11.2-WIN2012服务器端服务启动顺序][]**


[TC11.2支持的操作系统]:<https://github.com/james-gone/knowledge/wiki/tc112支持的操作系统>
[win2012操作系统安装]:<https://github.com/james-gone/knowledge/wiki/win2012操作系统安装>