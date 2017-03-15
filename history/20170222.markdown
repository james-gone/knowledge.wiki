## Task list

- 1个主要的任务
  *  Teamcenter PLM 系统升级过程指导意见

- 2个次要的任务
  * Teamcenter Server 服务器安装架构指导意见
  * wiki 知识库结构整理

- 临时任务
  * [] VIS内导出整车JT数据，不能正常下载
    + 本地先打开Professional的VIS
    + 解决方式尝试
      - 在TC 的结构管理器内加载好整车
      - 然后在通过VIS打开
      - 再次加载
      - 导出3D-JT
      - 出错的dll   ntdll.dll 网上搜索没有明确的解决方案，是ntdll.dll是windows本身的dll，可能和nVidia显卡驱动有关系。win7\8\10都有
    + ~~过程中，问题，怀疑与LICENSE的服务紧张和内存占用有关~~
      - ~~排除License问题~~
    + ME现场情况
      - VIS   MOCKUP
      - LICENSE 172.18.88.5
      - 单独加载时，在内存增长到842MB后基本没有变化了
      - 显卡 NVIDIA Quadro M4000, 驱动程序20160207-10.18.13.5474
      - 9:14 开始在TC内加载
      - 新研发大楼是1G网络，ME是100MB网络
      - 10:30加载完成，java内存没有超过900MB, 内存优化没有起效?
      - 10:39 vis内加载开始, 内存超过2G。
      - 10:41 vis内导出到d:/temp, 10:42开始保存文件
      - ~~windows是否有默认的内存管理设置，或者java限定大概8G?~~
      - vis有内存优化设置，在打开的界面-右键-性能调整
      - ray 的ip地址 172.21.16.22   license新版本服务
    + 客户端优化调试
      - 更新调整otw.bat内的java参数设置
      - 更新客户端fcc.xml内的缓存为8G
      - 修改调整3项注册表内容
        * 
```
HKLM\SYSTEM \CurrentControlSet\Control\Session Manager\Memory
Management
Value Name: DisablePagingExecutive
Value: 1
```
        * 
```
HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SubSystems
Value Name: Optional
Value: Empty to disable Posix
```

  * 以xmind重写，PLM项目技术影响因素复杂性
  * 给陈宏伟完整的TC客户端优化参数调整方式


- 想要进行开展的任务
  * Teamcenter sikll-map整理
  * 客户关系管理之license文件管理
  * 以开发脚本程序处理调度terminal任务的日志
  * 以开发程序重写调度的DispatcherClient服务
    + DispatcherClient可以并发多个任务
    + DispatcherSchedule服务可以并发多个任务
  * 开发定制基于工作操作流程的Teamcenter组织管理界面及功能

## Reading

- 正在读的书
  * [未知:将不确定转化为机会] 92%
  * [快乐的Linux命令行]
  * [软技能-代码之外的生存指南] 9%
  * Teamcenter 
    + MT25150_S_101 18%
    + Optimizing Teamcenter Client Performance Windows - Centric
  * [Python编程快速上手-让繁琐工作自动化] 33%
  * [LFS-BOOK-7.10] 13%
  * [精益创业-新创企业的成长思维] 43%
  * [麦肯锡意识] 14%

- 想要读的书
  * [安静:内向性格的竞争力]
  * [习惯的力量]
  * 再读[程序员的思维修炼:开发认知潜能的九堂课]
  * 再读 [技术的本质]
  * [系统化思维导论]
  * 再读 [系统之美]
