## 3个环境的TC服务器端

### Dev开发环境





### Test测试环境



### Product生产环境



## 3个角色的TC系统管理员



### Product运行维护管理员

- infodba
  * 服务器端TC服务的安装、配置、调整优化、补丁、扩充性能
  * 系统备份，迁移、升级
  * 日常各服务运行情况监控


### DevConfig开发配置管理员


- admin
  * BMIDE 调整与部署
  * Organization 组织、角色、人员、站点、卷
  * Access 权限
  * 系统环境变量，首选项配置

- dcproxy
  * Dispatcher调度相关配置
  * Dispatcher 任务处理
  * Dispatcher 运行情况监控
  * 辅助的dba



### Business业务流程规范管理员

- dba组内的实际用户
  * Workflow template 流程模板. 流程模板少于5个，由1个管理员维护;多的时候分工负责不同的流程模板
  * 流程错误处理
  * 数据错误处理
  * 流程规范的改进配置要求

### Teamcenter服务器端的其他用户

- License 服务，操作系统用户，
- Apache或者负载分发服务，操作系统用户
- Web server ，操作系统用户，weblogic或者websphere管理员用户
  * weblogic
- Pool server, 操作系统用户，pool manager 用户
  * manager
- Oracle DB server ，操作系统用户，OracleDB管理员用户
  * sys
  * system
  * infodba



## 定义不同运维事件级别、影响、注意事项



level 0   没有client到server的连接

level 1 只有1个client到server的连接

level 2 可以有多个 administrator client 到 server的连接

level 3 可以有 user client 到 server 的连接

