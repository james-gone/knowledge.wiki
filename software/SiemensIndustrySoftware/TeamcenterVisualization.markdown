## Teamcenter Visualization


- config 配置文件
  * vvcp.ini，文件位置`Teamcenter11.2\Visualization\VVCP\vvcp.ini`
  * File Paths 临时文件的路径。默认是系统的`temp`文件夹。可以修改设置
    + `tempFilePath=C:\TEMP`
  * Converter 转换设置。
    + DWG fonts DWG字体位置。默认没有设置。`DwgFontDirs=`
    + DWG 线宽设置和线宽和颜色的对应设置等。
    + 其它相关的类型：pdf，jpg，tiff，cgm，等
  * Prepare 准备设置
  * PVPrint 打印
  * PVExt 

###  Visualization 保存会话(session)、另存、导出和快照

- Export 导出JT
  * 命令`File-->Export`

- Save as 另存
  * 在 `PLMXML Preference`节目的`Save`页，勾选`Copy parts locally`。这样是将已经加载成功的整个结构相关的JT都保存到指定的位置。

详细使用方式见[按BOM结构批量导出TC系统内的JT数据](exportJTfromBOM)


- Snapshots 和 Product View。 从快照创建1个产品视图





###  Visualization 对大批量文件数据处理的两个方式

- JtSimplification Data

通过调度服务的转换器`Simpgen translator`, 转换生成上层装配件的简化JT数据。在TC Vis 内加载时，对整车数据先现在这些简化的JT数据，对需要查看的下级模块零件在结构展开的逐级加载。



- MMV
