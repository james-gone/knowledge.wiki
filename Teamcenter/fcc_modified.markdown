## TC fcc 4-tier调整

### 更新portal.bat

将 portal.bat 内第3行，复制更新 otwportal.bat 的行注释掉。不再更新 otwportal.bat. 不更新 otwportal.bat 后，每次更新后，系统会以初始的文件代替，所以更改后的 otwportal.bat 需要做好备份。
portal.bat 文件的位置

```
d:\Siemens\Teamcenter\OTW10\rac\
```

### 更新 [otwportal.bat](otwportal.bat)

调整设置 fcc.xml 文件的设置。

```
del %FMS_HOME%\tccs\fcc.xml
copy d:\Siemens\fcc.xml %FMS_HOME%\tccs\fcc.xml
```

调整设置 Teamcenter.exe 启动的参数设定。

```
:start_portal
cd /d %TPR%
set CLASSPATH=.;
set VM_XMX=4096m
set VM_XMS=4096m

@echo Starting Teamcenter Rich Client...
start Teamcenter.exe %* -nl en_US -vm "%JRE_HOME%\bin\javaw.exe" -vmargs -Xmx%VM_XMX% -Xms%VM_XMS% -Xverify:none -XX:SurvivorRatio=6 -XX:+UseParallelGC -XX:+DisableExplicitGC -XX:MaxPermSize=128m -Xbootclasspath/a:"%JRE_HOME%\lib\plugin.jar";"%JRE_HOME%\lib\deploy.jar";"%JRE_HOME%\lib\javaws.jar"
```

### 编辑修改 fcc.xml 并设置复制更新

编辑修改 fcc.xml 文件，更新缓存的设置.
- 在以下文件位置放修改好的模版

```
d:\Siemens\fcc.xml
```

- fcc 修改的内容有

```
13 <property name="FCC_LogFile" value="d:\fcc\fcc.log|/tmp/$USER/fcc.log" overridable="true"/> 
28 <property name="FCC_CacheLocation" value="d:\fcc\FCCCache|/tmp/FCCCache" overridable="true"/>          // 设置缓存的位置到 d 盘
30 <property name="FCC_CacheTableHashSize" value="1000" overridable="true"/>
31 <property name="FCC_MaxWriteCacheSize" value="20G" overridable="true"/>                                // 设置缓存大小 20G
32 <property name="FCC_MaxReadCacheSize" value="20G" overridable="true"/>
33 <property name="FCC_MinimumReadCacheAgeMinutes" value="240" overridable="true"/>
34 <property name="FCC_MinimumWriteCacheAgeMinutes" value="10" overridable="true"/>
35 <property name="FCC_MaximumReadCacheAge" value="180" overridable="true"/>                              //保留时间 180 天
36 <property name="FCC_MaximumWriteCacheAge" value="180" overridable="true"/>
37 <property name="FCC_ReadCachePurgeSizePercentage" value="25" overridable="true"/>
38 <property name="FCC_WriteCachePurgeSizePercentage" value="25" overridable="true"/>
40 <property name="FCC_WholeFileCacheSubdirectories" value="30" overridable="true"/>
```
注意 55 行 FSC 的 http 地址。


- other 其它

tccs 的 log 日志。 修改 tccs\starttccs.bat, 59 行。
```
set LOG_VOLUME_LOCATION=d:\fcc\logs\tccs
```

TC 默认输出的文件夹是 `c:/Temp`。 可以修改以下文件调整：
```
%TC_ROOT%\OTW10\rac\plugins\configuration_10000.1.0\client_specific.properties
```
```
17 TCExportDir=d:/temp
```








