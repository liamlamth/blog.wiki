## export/import
#### 1. before information
* pick a good holiday day time ,disable any job that accessing database  
  <code>[root@myserver ~] $ systemctl stop cron</code>
* login as system and create export directory  
  <code>sql> create or replace directory orclexp AS '/export/';</code>
* sql
  <details>
  <summary>re-execute</summary>
  <pre>
  drop table migrate_roles;
  drop table migrate_tables;
  drop table migrate_db_links;
  drop table migrate_sys_privs;
  drop table migrate_role_privs;
  drop table migrate_tab_privs;
  drop table migrate_objects;
  drop table migrate_indexes;
  drop table migrate_lobs;
  drop table migrate_sequences;
  drop table migrate_directories;
  drop table migrate_scheduler_jobs;
  drop table migrate_policies;
  </pre>
  </details>
  <pre>
  create table migrate_roles              as select * from dba_roles;
  create table migrate_tables             as select * from dba_tables;
  create table migrate_db_links           as select * from dba_db_links;
  create table migrate_sys_privs          as select * from dba_sys_privs;
  create table migrate_role_privs         as select * from dba_role_privs;
  create table migrate_tab_privs          as select * from dba_tab_privs;
  create table migrate_objects            as select * from dba_objects;
  create table migrate_indexes            as select * from dba_indexes;
  create table migrate_lobs               as select * from dba_lobs;
  create table migrate_sequences          as select * from dba_sequences;
  create table migrate_directories        as select * from dba_directories;
  create table migrate_scheduler_jobs     as select * from dba_scheduler_jobs;
  create table migrate_policies           as select * from dba_policies;
  </pre>

#### 2. export
* full export:  
  <code>[root@myserver ~] $ expdp <u>system/syspasswd@db_name</u> full=Y directory=<u>orclexp</u> dumpfile=<u>exp_full_220101A.dmp</u> logfile=<u>exp_full_220101A.log</u></code>
* partial export/import
  * table export: <code>[root@myserver ~] $ expdp <u>system/syspasswd@db_name</u> tables=<u>appowner.document,appowner.details</u> directory=<u>orclexp</u> dumpfile=<u>exp_table_220101A.dmp</u> logfile=<u>exp_table_220101A.log</u></code>
  * source export: <code>[root@myserver ~] $ expdp <u>system/syspasswd@db_name</u> schemas=<u>appowner</u> include=<u>sequence,procedure,function</u> directory=<u>orclexp</u> dumpfile=<u>exp_source_220101A.dmp</u> logfile=<u>exp_source_220101A.log</u></code>

#### 3. import
* <details>
  <summary>re-execute</summary>
  <pre>
  alter pluggable database <u>pdb_name</u> close immediate;
  drop pluggable database <u>pdb_name</u> including datafiles;
  </pre>
  </details>
  <pre>
  create pluggable database <u>PDB_NAME</u> admin user pdbadmin identified by <u>password</u> file_name_convert=('/u02/oradata/<u>CDB_NAME</u>/pdbseed/','/u02/oradata/<u>CDB_NAME</u>/<u>PDB_NAME</u>/');

  </pre>

#### problems after upgrade
* if user a is trying to select a <u>view owned by user b</u> that pointing to a <u>table owner by user c</u>,  
  even though user a is granted select right on the b.view and the c.table, error will be thrown.  
  <b>solution</b>: <code>grant select on c.table to b with grant option;</code>
  > ORA-01031: insufficient privileges   
* a user access a table that he didn't not owned over db link  
  <b>solution</b>: <code>grant inherit remote privileges on user <database_user> to <package_owner>;</code>  
  > ORA-25433: User Does Not Have INHERIT REMOTE PRIVILEGES Privilege On Connected User