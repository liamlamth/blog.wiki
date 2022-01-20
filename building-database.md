#### dbca creation
<pre>
[oracle@myserver ~]# dbca -silent -createDatabase \
 -templateName General_Purpose.dbc \
 -gdbname <u>SERVICE_NAME</u> -sid <u>SID_NAME</u> -responseFile NO_VALUE \
 -characterSet <u>ZHS16GBK</u> \                                                             ### cn:ZHS16GBK, en:WE8ISO8859P1
 -sysPassword <u>password</u> \
 -systemPassword <u>password</u> \
 -createAsContainerDatabase <u>false</u> \                                                   ### cdn/non-cdb
 -databaseType MULTIPURPOSE \
 -automaticMemoryManagement false \
 -totalMemory <u>12200</u> \                                                                 ### mb unit
 -storageType FS \
 -datafileDestination "<u>/u02/oradata/</u>" \
 -redoLogFileSize <u>300</u> \                                                               ### mb unit
 -emConfiguration NONE \
 -ignorePreReqs
</pre>

#### restore from backup
* [restore database](https://github.com/liamlamth/blog/wiki/backup#restore-database)

#### delete database
<pre>
dbca -silent -deleteDatabase -sourceDB <u>DB_NAME</u> -sysDBAUserName sys -sysDBAPassword <u>PASSWORD</u>
</pre>