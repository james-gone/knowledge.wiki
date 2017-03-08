## GRI TC 生产环境 调度Dispatcher及catia数模转换jt概要


### JT转换创建的时间

- CATPart 零件

每次Catia集成客户端保存CATPart文件进TC系统时，即向TC系统发起1个调度转换请求。


- CATProduct 组件

需要转换的组件数模对象，在TC的流程审批中，以handler的方式，调用pool server 服务器端的utility assy_jt_creator，将组件下级的CATPart对象的JT(数模?)转换为1个整体的JT。


### 调度转换JT的服务组成

- Dispatcher Client

1个服务节点，位于prddisp1(172.18.88.5).

查询数据库内的转换请求，组织调度任务的信息，提交调度任务给 Dispatcher Scheduler 服务。

- Dispatcher Scheduler

也叫 Dispatcher Server Scheduler.

1个服务节点，位于prddisp1(172.18.88.5).

接收 Dispatcher Client提交的转换请求任务，对任务排队，将任务指派可用的 Dispatcher Module服务。

- Dispatcher Module

也叫 Dispatcher Server Module.

当前总共配置13个 Module 服务。详细如下：

1. FMSTransferTOOL  位于prddisp1(172.18.88.5)
2. 1 位于 prddisp2(172.18.88.4) catiav5tojtdirect CATPart保存转换服务
3. 2 位于 prddisp2(172.18.88.4) catiav5tojtdirect CATPart保存转换服务
4. 3 位于 prddisp2(172.18.88.4) catiav5tojtdirect CATPart保存转换服务
5. 4 位于 prddisp2(172.18.88.4) catiav5tojtdirect CATPart保存转换服务
6. asyncservice	1个服务 位于prddisp2(172.18.88.4) 责信度检查更新服务
7. catiav5tojtdirectbigdata 1 位于 prddisp2(172.18.88.4) CATPart大于80MB以上的数模的分流转换服务，设定时间24小时。
8. 5 位于 prddisp2(172.18.88.3) catiav5tojtdirect CATPart保存转换服务
9. 6 位于 prddisp2(172.18.88.3) catiav5tojtdirect CATPart保存转换服务
10. 7 位于 prddisp2(172.18.88.3) catiav5tojtdirect CATPart保存转换服务
11. 8 位于 prddisp2(172.18.88.3) catiav5tojtdirect CATPart保存转换服务
12. 9 位于 prddisp2(172.18.88.3) catiav5tojtdirect CATPart保存转换服务
13. catiav5tojtdirectbigdata 1 位于 prddisp2(172.18.88.3) CATPart大于80MB以上的数模的分流转换服务，设定时间24小时。

- 补充说明

1. catiav5tojtdirect 服务转换Module上还配置有：tozipfile\catiav5tojt 两个服务。zip服务几乎没有用，catiav5tojt服务在少量的流程handler内还有调用。catiav5tojt和catiav5tojtdirect服务调用的实际JT转换器是相同的。
2. 当前的转换服务没有配置cgr转换jt的服务内容，所以一些catia集成只保存cgr数据对象时，转换不出jt.
3. ProE/Creo升级转换服务还未开始调试。




