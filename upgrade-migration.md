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
  create or replace directory orclexp AS '/export/';
  </pre>
* replicate tablespace
  * rebuild temp tablespace
    <pre>
    set lines 230;
    col file_name format a50;
    col maxbytes format 999999999999999;
    select file_name, tablespace_name, bytes, maxbytes, AUTOEXTENSIBLE from dba_temp_files;
    create temporary tablespace "TEMP02" tempfile...;
    alter database default temporary tablespace temp02;
    drop tablespace temp including contents and datafiles;
    create temporary tablespace "TEMP" tempfile...;
    alter database default temporary tablespace temp;
    drop tablespace temp02 including contents and datafiles;
    </pre>
  * build normal tablespace
    <pre>
    create bigfile tablespace "DATA" datafile...;
    </pre>
* optional step incase error  
  <code>SQL> grant become user to system;</code>
* import  
  * full import  
    <code>impdp system/<u>password</u>@<u>pdb_name</u> full=Y STREAMS_CONFIGURATION=N directory=<u>orclexp</u> dumpfile=<u>exp_full_220101A.dmp</u> logfile=<u>imp_full_220101A.log</u></code>
  * partial import and remote clone
    * <details>
      <summary>build schema</summary>
      <pre>
      create role <u>app_role</u>;
      create user <u>appuser_a</u> identified by <u>password</u> default tablespace <u>data</u> temporary tablespace <u>temp</u>;
      grant <u>app_role</u> to <u>appuser_a</u>;
      
      grant alter session to <u>appuser_a</u>;
      grant create session to <u>appuser_a</u>;
      grant create session to <u>appconnect</u>;
      
      grant create any synonym to <u>appowner</u>;
      grant create view to <u>appowner</u>;
      grant drop any synonym to <u>appowner</u>;
      grant flashback any table to <u>appowner</u>;
      grant select any table to <u>appowner</u>;
      grant unlimited tablespace to <u>appowner</u>;
      alter user <u>appowner</u> quota unlimited on <u>data</u>;
    
      create public database link <u>OLD_DB</u> using '<u>OLD_DB</u>';
      </pre>
      </details>
    * <details>
      <summary>remote clone</summary>
      <pre>
      create table <u>lob_table</u> tablespace <u>data</u> as select * from <u>lob_table</u>@<u>old_db</u>;
      create unique index <u>appowner</u>.<u>pk_lob_table</u> on <u>appowner</u>.<u>lob_table</u> (<u>column1</u>, <u>column2</u>)
      grant select on <u>appowner</u>.<u>lob_table</u> to <u>appuser_a</u>;
  
      create global temporary table <u>appowner</u>.<u>gtemp_table</u> 
      grant select on <u>appowner</u>.<u>lob_table</u> to <u>appuser_a</u>;
      grant insert on <u>appowner</u>.<u>lob_table</u> to <u>appuser_a</u>;
      grant update on <u>appowner</u>.<u>lob_table</u> to <u>appuser_a</u>;
      grant delete on <u>appowner</u>.<u>lob_table</u> to <u>appuser_a</u>;
      </pre>
      </details>
    * import
      <pre>
      impdp system/<u>password</u>@<u>pdb_name</u> tables=<u>appowner.document,appowner.details</u>, directory=<u>orclexp</u> dumpfile=<u>exp_table_220101A.dmp</u> logfile=<u>imp_table_220101A.log</u>
      impdp system/<u>password</u>@<u>pdb_name</u> schemas=<u>appowner</u> include=sequence,procedure,function directory=<u>orclexp</u> dumpfile=<u>exp_source_220101A.dmp</u> logfile=<u>imp_source_220101A.log</u>
      </pre>

#### 4. validation
* <details>
  <summary>compare migrate table with dba view</summary>
  <pre>
  -----------------------------------------------------------------------------------------------------------
  select a.role mg_role, b.role 
  from   migrate_roles a
  full outer join dba_roles b on a.role = b.role
  where  greatest(a.role, b.role) is null;
  -----------------------------------------------------------------------------------------------------------
  select * 
  from  (select table_name mg_table_name, tablespace_name mg_tablespace_name, num_rows mg_num_rows
         from migrate_tables
         where owner='<u>APPOWNER</u>') a
  full outer join 
        (select table_name, tablespace_name, num_rows 
         from dba_tables
         where owner='<u>APPOWNER</u>') b on mg_table_name = table_name
  where  greatest(mg_table_name, table_name) is null
  or 	 mg_num_rows <> num_rows
  or     mg_tablespace_name <> tablespace_name;
  -----------------------------------------------------------------------------------------------------------
  select a.owner mg_owner, a.db_link mg_db_link, a.username mb_username, a.host mb_host,
         b.owner, b.db_link, b.username, b.host
  from   migrate_db_links a
  full outer join dba_db_links b on a.owner=b.owner
                                and a.db_link=b.db_link
                                and a.username=b.username
                                and a.host=b.host
  -----------------------------------------------------------------------------------------------------------
  select a.grantee mg_grantee, a.privilege mg_privilege,
         b.grantee, b.privilege
  from   migrate_sys_privs a
  full outer join dba_sys_privs b on a.grantee=b.grantee and a.privilege=b.privilege
  where  greatest(a.privilege, b.privilege) is null
  order by a.grantee, a.privilege, b.grantee;<br>
  select a.grantee mg_grantee, a.granted_role mg_granted_role,
         b.grantee, b.granted_role
  from   migrate_role_privs a
  full outer join dba_role_privs b on a.grantee=b.grantee and a.granted_role=b.granted_role
  where greatest(a.granted_role, b.granted_role) is null
  order by a.grantee, a.granted_role, b.grantee;<br>
  select *
  from  (select grantee mg_grantee, owner mg_owner, table_name mg_table_name, privilege mg_privilege
         from migrate_tab_privs
         where grantee in ('<u>APPUSER_A</u>', '<u>APPUSER_B</u>')) a
  full outer join 
        (select grantee, owner, table_name, privilege
         from dba_tab_privs
         where grantee in ('<u>APPUSER_A</u>', '<u>APPUSER_B</u>')) b on mg_grantee=grantee 
  	                                             and mg_owner=owner 
  	                                             and mg_table_name=table_name 
  	                                             and mg_privilege=privilege
  where  greatest(mg_table_name, table_name) is null;
  -----------------------------------------------------------------------------------------------------------
  select a.*, b.*, 'alter '||object_type||' '||owner||'.'||object_name||' compile;' action
  from  (select owner mg_owner, object_name mg_object_name, object_type mg_object_type, status mg_status
         from   migrate_objects
         where  owner in ('<u>APPUSER_A</u>', '<u>APPUSER_B</u>')) a
  full outer join 
        (select owner, object_name, object_type, status
         from   dba_objects
         where  owner in ('<u>APPUSER_A</u>', '<u>APPUSER_B</u>')) b on mg_owner=owner 
  	                                            and mg_object_name = object_name 
  	                                            and mg_object_type=object_type
  where  greatest(mg_object_name, object_name) is null
  or     mg_status <> status;<br>
  <i>QUICK FIX:</i>
  @$ORACLE_HOME/rdbms/admin/utlrp.sql<br>
  declare 
      cursor c1 is 
          SELECT object_type,owner,object_name FROM DBA_objects where status = 'INVALID';
  begin
      for c1_rec in c1 loop
          if c1_rec.owner='PUBLIC' and c1_rec.object_type='SYNONYM' then
              execute immediate 'alter PUBLIC SYNONYM "'||c1_rec.object_name||'" compile';
          elsif c1_rec.object_type='PACKAGE BODY' then
              execute immediate 'alter PACKAGE "'||c1_rec.owner||'"."'||c1_rec.object_name||'" compile';
          elsif c1_rec.object_type='TYPE BODY' then
              execute immediate 'alter TYPE "'||c1_rec.owner||'"."'||c1_rec.object_name||'" compile';
          else 
              execute immediate 'alter '||c1_rec.object_type||' "'||c1_rec.owner||'"."'||c1_rec.object_name||'" compile';
          end if;
      end loop;
  end;
  /
  -----------------------------------------------------------------------------------------------------------
  select 'create synonym '||OWNER||'.'||SYNONYM_NAME||' for '||TABLE_OWNER||'.'||TABLE_NAME||';' from migrate_synonyms where table_owner = '<u>APPOWNER</u>';
  -----------------------------------------------------------------------------------------------------------
  select *
  from  (select table_name mg_table_name, count(index_name) mg_index_count
         from migrate_indexes
         where owner = '<u>APPOWNER</u>'
         group by owner, table_name) a
  full outer join 
        (select table_name, count(index_name) index_count
         from dba_indexes
         where owner = '<u>APPOWNER</u>'
         group by owner, table_name) b on mg_table_name = table_name
  where  mg_index_count <> index_count 
  or     greatest(mg_table_name, table_name) is null;
  -----------------------------------------------------------------------------------------------------------
  select 'migrate_lobs', count(*) from migrate_lobs where owner='<u>APPOWNER</u>'
  union all
  select 'dba_lobs', count(*) from dba_lobs where owner='<u>APPOWNER</u>';
  
  select 'migrate_sequences', count(\*) from migrate_sequences where sequence_owner='<u>APPOWNER</u>'
  union all
  select 'dba_sequences', count(*) from dba_sequences where sequence_owner='<u>APPOWNER</u>';<br>
  select * from dba_directories
  </pre>
  </details>
  

#### problems after upgrade
* if user a is trying to select a <u>view owned by user b</u> that pointing to a <u>table owner by user c</u>,  
  even though user a is granted select right on the b.view and the c.table, error will be thrown.  
  <b>solution</b>: <code>grant select on c.table to b with grant option;</code>
  > ORA-01031: insufficient privileges   
* a user access a table that he didn't not owned over db link  
  <b>solution</b>: <code>grant inherit remote privileges on user <database_user> to <package_owner>;</code>  
  > ORA-25433: User Does Not Have INHERIT REMOTE PRIVILEGES Privilege On Connected User