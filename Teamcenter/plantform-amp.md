## Applications

### My Teamcenter

### Structure Manager

### Organization

### Access Manager

### Classification

### Workflow Designer

### Manufacturing Process Planner

### Multi-Structure Manager

### Lifecycle Viewer

### Change Manager

### Content Management

### Project

### Query Builder


## Installation, Configuration and Upgrade

- TC系统安装配置的复杂性从易到难
  * 模块和更新
    1. TC基本系统安装
    2. TC基本系统带附加模块
    3. TC系统迁移服务器
    4. TC系统升级
    5. TC系统跨多版本升级
  * 用户数量规模
    1. users number < 50     		//2~3个顾问
    2. 50  <= users number < 100	//3~4个	
    3. 100 <= users number < 300	//4~6个
    4. 300 <= users number < 500	//6个以上，视具体的业务领域划分
    5. 500 <= users number		//8个以上，视具体的业务领域和其它团队人员
  * TC系统服务器端架构复杂性
    1. 1个TC服务器、1个数据库服务器
    2. 独立的Web服务器、TC服务器、数据库服务器、卷存储服务器
    3. 具有2个或多个并发负载均衡的Web服务器、TC服务器;独立的数据库服务器、卷服务器
    4. 具有2个或多个并发负载均衡的Web服务器、TC服务器;数据库服务器RAC集群或者HA热备;独立的卷服务器,独立的存储备份
    5. 在4或者5的基础上，有异地的卷服务器和缓存服务
    6. 多站点TC系统，不同系统间有数据交流协同;各个TC系统存在有并发负责均衡、数据库RAC集群或/及热备，多个多地本地卷等
  * 其它增加复杂性的影响因素
    +. 多MCAD\ECAD
    +. 服务器端\客户端多种操作系统
    +. 多个外部系统数据交互集成



### Upgrade

- Target 升级目标
- Upgrade Plan 升级计划
- Prepare 升级准备
- 1st OOTB标准升级操作过程
- 2nd 以生产环境数据验证升级过程
- 3rd 实际生产环境升级执行



## Customaziation and Development

### Business Module IDE
