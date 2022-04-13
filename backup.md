### restore database
#### restore standalone database (non-cdb)
1. prepare backup file and 
2. create database
   1. modify oraenv config
      <pre>
      [oracle@myserver ~]# vi /etc/oratab                            ### not important for short time usage
      <i><u>DB_NAME</u>:<u>/u01/app/oracle/product/19.0.0/dbhome_1</u>:N</i>
      </pre>
   2. modified pfile
   3. create audit directory, following pfile
3. rman restore
   <pre>
   [oracle@myserver ~]$ rman target /
   RMAN> startup nomount;
   RMAN> restore controlfile from '<u>/backup/control_DBNAME_20220101001001.ctl</u>';
   RMAN> alter database mount;
   RMAN> set decryption identified by <u>decrypt_password</u>;
   RMAN> restore database;
   RMAN> recover database until available redo;
   RMAN> alter database open resetlogs;
   </pre>


#### restore RAC to standalone database
<details>
<summary>pfile setting</summary>
<pre>
SHPD.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/<u>DB_NAME</u>/adump'
*.audit_trail='db'
*.compatible='19.0.0'
*.control_files='/u06/oradata/<u>DB_NAME</u>/control01.ctl','/u02/oradata/<u>DB_NAME</u>/control02.ctl'
*.db_block_size=8192
*.db_name='<u>DB_NAME</u>'
*.diagnostic_dest='/u01/app/oracle'
*.log_archive_dest_1='location=/u99/oradata/<u>DB_NAME</u>/archive/'
*.log_archive_format='<u>DB_NAME</u>_ARCH_%t_%s_%r.arc'
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.pga_aggregate_target=12470m
*.processes=1920
*.remote_login_passwordfile='EXCLUSIVE'
*.sga_target=37407m
*.standby_file_management='AUTO'
##*.db_file_name_convert='+SHDATA/','/u02/oradata/'                                                      ### this only works in duplicate command, not applicable in restore backup
##*.log_file_name_convert='+ARCH/','/u02/oradata/'                                                       ### this only works in duplicate command, not applicable in restore backup
</pre>
</details>

1. script
   <pre>
   #!/bin/bash
   LOG=/operation/log/`basename $0|sed s/.sh//g`_`date +%Y%m%d_%H%M`.log
   
   (
   export ORACLE_SID=<u>DB_NAME</u>
   export PATH=$PATH:/usr/local/bin
   export ORAENV_ASK=NO
   . oraenv
   NLS_DATE_FORMAT='DD-MM-YYYY HH24:MI:SS'; export NLS_DATE_FORMAT                              ### optional
   NLS_LANG='AMERICAN_AMERICA.WE8ISO8859P1'; export NLS_LANG                                    ###
   
   echo "$(date +'[%F %X]') begin restoring backup"
   
   sqlplus / as sysdba << EOF                                                                   ### cleaning directory
   shutdown abort;
   EOF
   rm -rf <u>/u02/oradata/DB_NAME/</u>
   
   rman << EOF
   connect target;
   startup nomount;
   set decryption identified by <u>decrypt_password</u>;
   restore controlfile from '<u>/u02/DB_NAME/DB_NAME_autoctl_c-235490133-20220101-00.bkp</u>';
   alter database mount;
   CONFIGURE DEVICE TYPE DISK PARALLELISM 5;                                                    ### applicable when different backup location
   CONFIGURE CHANNEL 1 DEVICE TYPE DISK FORMAT '<u>/new_backup_dir/%d_%T_%t_%s.bkp</u>';               ### applicable when different backup location
   CONFIGURE CHANNEL 2 DEVICE TYPE DISK FORMAT '<u>/new_backup_dir/%d_%T_%t_%s.bkp</u>';               ###
   CONFIGURE CHANNEL 3 DEVICE TYPE DISK FORMAT '<u>/new_backup_dir/%d_%T_%t_%s.bkp</u>';               ###
   CONFIGURE CHANNEL 4 DEVICE TYPE DISK FORMAT '<u>/new_backup_dir/%d_%T_%t_%s.bkp</u>';               ###
   CONFIGURE CHANNEL 5 DEVICE TYPE DISK FORMAT '<u>/new_backup_dir/%d_%T_%t_%s.bkp</u>';               ###
   run {
   catalog start with '<u>/new_backup_path/</u>' noprompt;                                             ### applicable when different backup location
   set newname for datafile 1 TO '<u>/u02/oradata/DB_NAME/system.dbf</u>';                             ### a must when different storage
   set newname for datafile 2 TO '<u>/u02/oradata/DB_NAME/work.dbf</u>';                               ### 
   set newname for datafile 3 TO '<u>/u02/oradata/DB_NAME/sysaux.dbf</u>';                             ### 
   set newname for datafile 4 TO '<u>/u02/oradata/DB_NAME/undotbs.dbf</u>';                            ### 
   set newname for datafile 5 TO '<u>/u02/oradata/DB_NAME/ts_audio.dbf</u>';                           ### 
   set newname for TEMPFILE 1 TO '<u>/u02/oradata/DB_NAME/bigtemp.dbf</u>';                            ### 
   restore database;
   switch datafile all;
   switch tempfile all;
   alter database flashback off;
   recover database;
   }
   
   echo "$(date +'[%F %X]') complete restoring backup"
   ) >$LOG 2>&1
   </pre>

2. post-cleaning
   <pre>
   SQL> select a.group#, a.thread#, a.sequence#, a.archived, a.status, b.member as redolog_file_name, (a.bytes/1024/1024) as size_mb from v$log a join v$logfile b on a.group#=b.group# order by 1;
   SQL> alter system set db_create_online_log_dest_1='<u>/u02/oradata/</u>';
   SQL> alter database open resetlogs;
   </pre>

* errors
  <pre>
  RMAN> restore database;
  channel ORA_DISK_2: errors found reading piece handle=/old_backup_path/DB_NAME_20220104_1093050304_160625.bkp
  channel ORA_DISK_2: failover to piece handle=/new_backup_path/DB_NAME_20220104_1093050304_160625.bkp tag=DB_NAME_DB_FULL_BK
  channel ORA_DISK_2: restored backup piece 1
  channel ORA_DISK_2: restore complete, elapsed time: 01:37:08
  >> solution: <b><i><u>it is normal and no damage caused</u></i></b>
  >> cause:    <b><i>when the backup location is different from the original</i></b>
  
  
  RMAN> alter database open resetlogs;
  RMAN-00571: ===========================================================
  RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
  RMAN-00571: ===========================================================
  RMAN-03002: failure of sql statement command at 01/01/2022 00:00:0
  ORA-00349: failure obtaining block size for '+ARCH'
  ORA-29701: unable to connect to Cluster Synchronization Service
  ORA-29701: unable to connect to Cluster Synchronization Service
  ORA-29701: unable to connect to Cluster Synchronization Service
  >> solution: <b><i><u>make post-cleaning</u></i></b>
  >> cause:    <b><i>online log creation path is set to old path (ASM)</i></b>
  
  
  SQL> alter database drop logfile group 100;
  alter database drop logfile group 100
  *
  ERROR at line 1:
  ORA-01623: log 100 is current log for instance DB_NAME (thread 1) - cannot drop
  ORA-00312: online log 100 thread 1: '+ARCH'
  >> solution: <b><i><u>make post-cleaning. below statement can be used to forcefully clean corrupted redo file</u></i></b>
               SQL> alter database clear unarchived logfile group <u>100</u>;
  >> cause:    <b><i>after opened database, if the new valid path for online redo log is still not set, the invalid online log will be bind even if the log doesn't exist </i></b>
  
  
  SQL> alter database noarchivelog;
  SQL> alter database open resetlogs;
  alter database open resetlogs
  *
  ERROR at line 1:
  ORA-00600: internal error code, arguments: [ksvworkmsgalloc: bad reaper], [0x080010003], [], [], [], [], [], [], [], [], [], []
  >> solution: <b><i><u>clear unarchived logfile</u></i></b>
  >> cause:    <b><i>corrupted logfile (online redo log) is being used (clearing_current)</i></b>
  </pre>