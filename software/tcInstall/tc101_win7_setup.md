- computername=jamesWIN7 james/guan  
- qqpinyin\vim\totalcommander\adobe reader xi\office2007\firefox27.1  
-  setup jdk   
    1.  jdk7u45 64bit  
``` setx java_home c:\java\jdk1.7.0_45 ```  
``` setx jre_home c:\java\jdk1.7.0_45 ```  
``` setx path c:\java\jdk1.7.0_45;%path% ```  
``` setx oracle_home c:\app\oracle11gr2\product\11.2.0\dbhome_1\ ```
- oracle11gr2 64bit  
    1. netca  
    2. copy dbtemplate  
        1. copy tc10.1.0_win64_*.zip c:\tools
        2. mkdir tc10.1
        3. move tc10.1.0* tc10.1
        4. cd tc10.1
        5. unzip tc10.1*
        6. copy c:\tools\tc10.1\tc\db_scripts\oracle\* c:\app\oracle11gr2\product\11.2.0\dbhome_1\assistants\dbca\templates\
    3. dbca SID=tc10
< lisener can\'t start?\'
    1. add host  ```10.0.2.15 jamesWIN7```  
``` cd oracle_home\bin``` 
``` lsnrctl stop```  
``` lsnrctl start```  
``` sys/guan25```  
```character sets =utf8```   
1. install SPLM license server lmtools
1. install Teamcenter
office integration need prerequisites c:\tools\tc10.1\additional_applications\OfficeClient\ISSetupPrerequisites\
a. solutions
1. Enterprise Server
2. Two-tier client
3. BMIDE
b. functionl part
1. Teamcenter base
2. Two-tier client
3. BMIDE 2-tier
4. J2EE server
5. FMS
6. lifecycle Visualization 
7. Teamcenter Integration for NX 
8. Teamcenter Client for Microsoft Office
9. Change Management
10 
c tc10 ok
