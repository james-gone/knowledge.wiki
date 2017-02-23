### [Oracle数据库的备份方法][]

### SQL SERVER for SmarTeam

- 准备工作

确认没有客户端连接

- 手工备份数据库
    - 停止　SQL SERVER　服务
        - 登录　SQL SERVER　management studio
        - 停止数据库服务
    - 复制数据库文件到备份文件夹
        - 在　management studio 查看对应的数据库PLMDB的文件所在位置
        - 复制　PLMDB.MDF　和　PLMDB_LOG.LDF　文件到备份文件夹即可
- 手工备份电子仓库
    - 在数据库停止服务的时候，将电子仓库整体复制到备份文件夹．
- 备份其他图标＼脚本＼语言包等
    - 手工复制　icons script SmarTeamNLS文件夹到备份文件夹
- 备份完成，恢复服务
    - 启动恢复数据库服务
        - 在　SQL SERVER　management studio 内启动数据库服务即可

[Oracle数据库的备份方法]:<https://github.com/james-gone/knowledge/wiki/Oracle数据库的备份方法>
