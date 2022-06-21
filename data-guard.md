* reference: https://oracle-base.com/articles/12c/data-guard-setup-using-broker-12cr2
<pre>
-- primary
---- redo log setup 
------ check log information
select a.*,bytes/1024/1024 from v$log a;
select * from v$logfile;

------ configure redo log (optional, not affecting dataguard setup) 
------ enlarge existing 3 redo log and add 3 additional log file
alter database add logfile 
group 4 ('/u02/oradata/<u>CDB_NAME</u>/redo04.log') size 512M, 
group 5 ('/u02/oradata/<u>CDB_NAME</u>/redo05.log') size 512M, 
group 6 ('/u02/oradata/<u>CDB_NAME</u>/redo06.log') size 512M;
alter system switch logfile;                                           --- until all new group were switched, i.e. until group 6
alter system checkpoint;

alter database drop logfile group 1, group 2, group 3;
[oracle@myserver1 ~]$ rm /u02/oradata/<u>CDB_NAME</u>/redo01.log                  --- remove os file
[oracle@myserver1 ~]$ rm /u02/oradata/<u>CDB_NAME</u>/redo02.log
[oracle@myserver1 ~]$ rm /u02/oradata/<u>CDB_NAME</u>/redo03.log
alter database add logfile 
group 1 ('/u02/oradata/<u>CDB_NAME</u>/redo01.log') size 512M, 
group 2 ('/u02/oradata/<u>CDB_NAME</u>/redo02.log') size 512M, 
group 3 ('/u02/oradata/<u>CDB_NAME</u>/redo03.log') size 512M;
alter system switch logfile;                                          --- until all new group were switched, i.e. until group 3

------ configure standby redo log
alter database add standby logfile ('/u02/oradata/<u>CDB_NAME</u>/standby_redo01.log') size 512M;
alter database add standby logfile ('/u02/oradata/<u>CDB_NAME</u>/standby_redo02.log') size 512M;
alter database add standby logfile ('/u02/oradata/<u>CDB_NAME</u>/standby_redo03.log') size 512M;
alter database add standby logfile ('/u02/oradata/<u>CDB_NAME</u>/standby_redo04.log') size 512M;
alter database add standby logfile ('/u02/oradata/<u>CDB_NAME</u>/standby_redo05.log') size 512M;
alter database add standby logfile ('/u02/oradata/<u>CDB_NAME</u>/standby_redo06.log') size 512M;
alter database add standby logfile ('/u02/oradata/<u>CDB_NAME</u>/standby_redo07.log') size 512M;

alter system set standby_file_management=auto;                        --- the standby will also have this parameter in below rman duplicate
                                                                          replicate files addition and deletion on primary,
                                                                          during below rman primary, the redo log files will also be created on standby

-- both primary and standby
---- tnsnames.ora
---- must use SID instead of service name
<u>CDB_NAME</u> =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = <u>myserver1.local</u>)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SID = <u>CDB_NAME</u>)
    )
  )

<u>CDB_NAME_STBY</u> =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = <u>myserver2.local</u>)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SID = <u>CDB_NAME</u>)
    )
  )

---- listener.ora
-- primary
SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (GLOBAL_DBNAME = <u>CDB_NAME</u>_DGMGRL)
      (ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1)
      (SID_NAME = <u>CDB_NAME</u>)
    )
  )
-- standby
SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (GLOBAL_DBNAME = <u>CDB_NAME_STBY_DGMGRL</u>)
      (ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1)
      (SID_NAME = <u>CDB_NAME</u>)
    )
  )

-- both primary and standby
---- will affect database service, please do it in non-business time
[oracle@myserver ~]$ lsnrctl stop
[oracle@myserver ~]$ lsnrctl start

-- standby
---- pfile
[oracle@myserver2 ~]$ vi /tmp/init<u>CDB_NAME_STBY</u>.ora
<i>
  *.db_name=<u>CDB_NAME</u>
  *.memory_max_target=32212254720                                     --- if standby has lesser memory resources
  *.memory_target=32212254720                                         ---
</i>

---- directories
[oracle@myserver2 ~]$ mkdir -p /u02/oradata/<u>CDB_NAME</u>/pdbseed
[oracle@myserver2 ~]$ mkdir -p /u02/oradata/<u>CDB_NAME</u>/<u>PDB_NAME1</u>
[oracle@myserver2 ~]$ mkdir -p /u02/oradata/<u>CDB_NAME</u>/<u>PDB_NAME2</u>

---- password
[oracle@myserver2 ~]$ orapwd file=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/orapw<u>CDB_NAME</u> password=<u>mypassword</u> entries=10 format=12

startup nomount pfile='/tmp/init<u>CDB_NAME_STBY</u>.ora';

---- duplicate
rman TARGET sys/<u>mypassword</u>@<u>CDB_NAME</u> AUXILIARY sys/<u>mypassword</u>@<u>CDB_NAME_STBY</u>
DUPLICATE TARGET DATABASE
  FOR STANDBY
  FROM ACTIVE DATABASE
  DORECOVER
  SPFILE
    SET db_unique_name='<u>CDB_NAME_STBY</u>' COMMENT 'Is standby'
	SET memory_max_target='32212254720'                           --- if standby has lesser memory resources
	SET memory_target='32212254720'                               --- customize based on primary value
	SET pga_aggregate_limit='30G'                                 --- 
	SET pga_aggregate_target='0'                                  ---
    SET db_file_name_convert='/u02/oradata/<u>CDB_NAME</u>/','/u02/oradata/<u>CDB_NAME</u>/'
    SET log_file_name_convert='/u02/oradata/<u>CDB_NAME</u>/','/u02/oradata/<u>CDB_NAME</u>/'
    SET job_queue_processes='0'
  NOFILENAMECHECK;

---- possible errors during duplicate
<details>
<summary>ORA-04031: unable to allocate 104 bytes of shared memory</summary>
ORA-04031: unable to allocate 104 bytes of shared memory ("shared pool","select ks.inst_id,ksuxsins,k...","SQLA^d6bab27","opn: qkexrInitOpn")
<b>solution:</b> add memory_target in pfile
</details>
<details>
<summary>ORA-00845: MEMORY_TARGET not supported on this system</summary>
<b>solution:</b> check /dev/shm by [df -h]
</details>

-- both primary and standby
---- start data guard
alter system set dg_broker_start=true;

-- primary
dgmgrl sys/<u>mypassword</u>@<u>CDB_NAME</u>
CREATE CONFIGURATION <u>cdb_name</u>_dg_config AS PRIMARY DATABASE IS <u>CDB_NAME</u> CONNECT IDENTIFIER IS <u>CDB_NAME</u>;
ADD DATABASE <u>CDB_NAME_STBY</u> AS CONNECT IDENTIFIER IS <u>CDB_NAME_STBY</u> MAINTAINED AS PHYSICAL;
ENABLE CONFIGURATION;
SHOW CONFIGURATION;
SHOW DATABASE <i>verbose</i> <u>cdb_name</u>;
SHOW DATABASE <i>verbose</i> <u>cdb_name_stby</u>;

-- if primary cannot be restart at the end during switch over (but still succeed to switch over)
-- check dataguard service_name
edit database <u>cdb_name</u> set property staticconnectidentifier=
'(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=myserver1.local)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=<u>CDB_NAME</u>_DGMGRL<del>.local</del>)(INSTANCE_NAME=<u>CDB_NAME</u>)(SERVER=DEDICATED)))';

edit database <u>cdb_name_stby</u> set property staticconnectidentifier=
'(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=myserver2.local)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=<u>CDB_NAME_STBY</u>_DGMGRL<del>.local</del>)(INSTANCE_NAME=<u>CDB_NAME</u>)(SERVER=DEDICATED)))';
</pre>
* switchover / failover
<pre>
-- primary
SWITCHOVER TO <u>cdb_name_stby</u>;

-- standby
---- if flashback is off, primary cannot be switched back and need to rebuild
FAILOVER TO <u>cdb_name_stby</u>;
</pre>
* the standby can additionally change to read-only mode for offloading some heavy sql, e.g. report
