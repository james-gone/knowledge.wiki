## 按BOM结构批量导出TC系统内的JT数据

1. 在MyTeamcenter 内找到需要导出的JT数据的BOM结构。发送到结构管理器(Structure Manager)。或者多结构管理器(Multi-Structure Manager), 制造工艺规划器(Manufacturing Process Planner)。直接用结构管理器打开BOM结构也可以。

2. 在结构管理器内打开数据板视图(Data Panel)。通过菜单`View-->Show/Hide Data Panel`, 或者点击工具条栏上的命令按钮。

3. Data Panel 切换到 Graphics 图形查看页。

4. 选择合适的版本规则。默认的版本规则是`Latest Working`。

5. 加载需要的配置变量规则。Set option values for slected modules.通过菜单`Tools-->Vanriants-->Configure Vanriants...`, 或者点击工具栏命令。
  1. 点击 Load，打开变量配置规则选择界面。
  2. 勾选需要的配置。__OK__
  3. __Apply__, __OK__

6. 在结构管理器勾选需要查看、导出的结构。

7. 勾选后，系统开始加载数据。在Data Panel 的 Graphics 页面内查看确认加载的数据完整正确。

8. 加载完成的数据，在菜单内取消对非配置对象的显示。菜单`View-->Show Unconfigured`3项选择(Vanriants, By Occurrences Effectivity, Changes)

9. 发送到Teamcenter Visualization。菜单`File-->Open in Lifecycle Visualization`, 或者工具栏命令按钮。

10. 检查确认在 TC Vis 内加载完整正确。

11. 点击`File-->Save as`。在弹出的`PLMXML Preference`对话框内的`Save`页面，勾选`Copy parts locally`。确定。

12. 选择保存到本地指定的文件夹内。

13. 保存需要一定的时间。保存完成后，用文件夹内的plmxml对象，在TC Vis内可以打开全部的数据。
