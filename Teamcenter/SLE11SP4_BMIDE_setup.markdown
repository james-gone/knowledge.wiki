## BMIDE setup on SUSE Linux Enterprise 11 SP4

### 准备工作

- SLE 虚拟机安装
- vbox additions 增强工具安装
- vbox 共享文件夹挂载
- windows 共享文件夹挂载
- jdk 安装
- svn安装 用于获取BMIDE的项目包
- 安装目标文件夹准备和安装包文件准备
  * 新建文件夹`/app`, 更改所有者为当前用户
  * 新建子文件夹`/app/source`, 解压缩准备好的安装包到 source.
- 需要的安装包是`TC10.1_lnx64.zip`和`Tc10.1.7_patch_1_lnx64.zip`

```
unzip TC10.1_lnx64.zip
unzip Tc10.1.7_patch_1_lnx64.zip
```


### 用tem安装BMIDE

进入10.1.7.1解压后的文件夹。
```
cd lnx64
```

执行 tem 安装
```
./tem.sh -jre /usr/java/default
```

1. 选择安装语言 `English`
2. 点击`Install` 开始安装
3. 点击`...` 添加10.1.0 的原始安装包文件夹
4. 更新记录配置文件的名称`ID:qatc1071, Description:qa_tc_10_7_1`
5. 仅安装Standalone的BMIDE，部署使用服务器端的tem部署方式
6. 安装目录设置为`/app/Siemens/Teamcenter10`
7. JDK path位置`/usr/java/jdk1.7.0_45`
8. 需要添加的模板
  * foundation_template           -------ok
  * integration4catia_template    ----browser to find this feature.
  * cm_template         ----ok
  * cmtemserver_template     ----ok
  * esmbase_template            ----ok
  * tm0tsm_template           ----ok
  * cmtps_template               ---ok
  * esmsoftware_template            ---ok
  * esmprocessor_template         ---ok
  * csi(Change adn Schedule Management Interface)   ----ok
9. finish


### 启动 BMIDE 导入项目文件

- 启动

```
cd /app/Siemens/Teamcenter10/bmide/client
./bmide.sh
```
- 导入项目文件

```
File --> Import
Business Modeler IDE --> Import Business Modeler IDE Template Project
Project contents:   Browse to Template folder
Select active file : default.xml
Prfix: defautl
Dependent template directory: /app/Siemens/Teamcenter10/bmide/template
Code Output Location: default same to Template folder
finish
```



### BMIDE 生成部署包

- File --> New --> Other
- Business Modeler IDE --> Package Template Extensions
- 不勾选 Next
- 默认 Project, Use default location, Finish

```
Project: $GTemplate
Target folder: /QA-bmide/$GTemplate/output/lnx64/packageing/full_update
```

- 将`/output/lnx64/packageing/full_update/`文件夹打包

```
tar -zcvf full_update20170323.tar.gz $TEMPLATE-folder/output/lnx64/packageing/full_update/
```

### 在 server 端用 tem 执行部署

- 推送部署包到 qasvr 

```
scp full_update20170323.tar.gz infodba@qasvr:/home/infodba/configuration/model
```

- 带 X 窗口登录 qasvr

`ssh -X infodba@qasvr`

- 解压缩部署包

```
tar -zxvf full_update20170323.tar.gz
```

- 进 pool manager web 管理页面，停止服务

```
firefox http://qasvr:8082
```

查看当前的用户，通知用户退出测试环境后。关闭 pool 服务。


- 启动 tem 更新配置

```
cd /app/Siemens/Teamcenter10/install
./tem.sh
```

- 更新过程
  * Confiuration Manager
  * Feature Maintenance
  * Media Verification
  * infodba/infodba
  * Updatte Database (Full update)
  * Confirmation
  * Install


- 重新启动 pool server

```
cd /app/Siemens/Teamcenter10/pool_manager/confs/TC_QA/
nohup ./mgrstart &
```
- 登录客户端检查确认部署


