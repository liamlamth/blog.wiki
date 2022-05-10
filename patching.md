#### patching stand alone
1. opatch version
2. opatch prereq CheckConflictAgainstOHWithDetail -ph ./
3. shutdown database/listener
4. opatch apply
5. open database/listener
6. datapatch for each database (. oraenv)
7. check result

#### patching dataguard
<pre>
in primary
$ dgmgrl /
DGMGRL> show database verbose <u>pri_db</u>
DGMGRL> edit database <u>pri_db</u> set state='LOG-TRANSPORT-OFF';

### in standby
$ lsnrctl status
$ lsnrctl stop
SQL> shutdown immediate
$ opatch apply
$ lsnrctl start
SQL> startup mount

in primary
$ lsnrctl status
$ lsnrctl stop
SQL> shutdown immediate
$ opatch apply
$ lsnrctl start
SQL> startup
$ cd $ORACLE_HOME/OPatch
$ ./datapatch -verbose

$ dgmgrl /
DGMGRL> edit database <u>pri_db</u> set state='ONLINE';
</pre>

#### datapatch result  
<pre>
set lin 170
select install_id, patch_id, patch_type, action, status, action_time from dba_registry_sqlpatch;
</pre>

<details>
<summary>ORA-04031: unable to allocate 4096 bytes of shared memory</summary>
<pre>
ORA-04031: unable to allocate 4096 bytes of shared memory ("java pool","oracle/aurora/rdbms/Handle","JOXLE^7214e98f",":SGAClass")
ORA-06512: at "SYS.DBMS_JAVA", line 587
ORA-06512: at line 1
</pre>
<b>solution:</b> alter system set memory_max_target=8G scope=spfile;

***

</details>

<details>
<summary>ORA-65033: a common privilege may not be granted or revoked on a local object</summary>
<pre>
during datapatch,
Patch 33806138 apply (pdb <u>MYPDB1</u>): WITH ERRORS
  logfile: /u01/app/oracle/cfgtoollogs/sqlpatch/33806138/24740917/33806138_apply_<u>MYCDB</u>_<u>MYPDB1</u>_2022May01_00_00_00.log (errors)
  -> Error at line 401: script rdbms/admin/backport_files/bug_32583355_apply.sql
      - ORA-65033: a common privilege may not be granted or revoked on a local object
      - ORA-06512: at line 185
      - ORA-06512: at line 61
      - ORA-06512: at line 54
      - ORA-06512: at line 130
</pre>
<b>solution:</b> it is expected that the CDB datapatching is success but errors in its all pdbs.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;check the mentioned sql script and those error lines.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the best solution is to rebuild the database<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>the workaround</b> is to ignore this error for each pdb datapatching: <code>./datapatch -apply 33806138 -ignorable_errors ORA-65033 -pdbs MYPDB1</code>

***

</details>

<details>
<summary>OUI-67073:UtilSession failed: Prerequisite check "CheckActiveFilesAndExecutables" failed.</summary>
<pre>
Following active executables are not used by opatch process :
/u01/app/19.0.0.0/grid/lib/libclntsh.so.19.1                              ### or something else
Following active executables are used by opatch process :
/u01/app/19.0.0.0/grid/lib/libclntsh.so.19.so                             ### or something else
[Jan 01, 2022 00:00:00 AM] [SEVERE] OUI-67073:UtilSession failed: Prerequisite check "CheckActiveFilesAndExecutables" failed.
</pre>
<b>solution:</b> restart server. because some process are not released and directly killing process may bring side-effect

***

</details>

<details>
<summary>OPATCHAUTO-72050</summary>

<pre>
OPATCHAUTO-72050: System instance creation failed.
OPATCHAUTO-72050: Failed while retrieving system information.
OPATCHAUTO-72050: Please check log file for more details.

2022-01-01 00:00:00,182 SEVERE [1] com.oracle.glcm.patch.auto.db.integration.model.productsupport.topology.Topology
Creator - Not able to retrieve system instance details :: Unknown host name in config:myserver2
</pre>
<b>solution:</b> purge remaining data of abandoned node2: myserver2
<pre>
[root@myserver1 ~]# crsctl stat res -p | grep -i <u>NODE_NAME</u>
[oracle@myserver1 ~]$ dbca -silent -deleteInstance -nodeList <u>NODE_NAME</u> -gdbName <u>DB_NAME</u> -instanceName <u>INST_NAME</u> -sysDBAUserName sys -sysDBAPassword <u>PASSWORD</u>
</pre>

***

</details>

<details>
<summary>OPATCHAUTO-72141</summary>
<pre>
OPATCHAUTO-72141: Grid patching cannot be performed in rolling mode.
OPATCHAUTO-72141: Grid is installed only on a single node.
OPATCHAUTO-72141: Execute opatchauto in non-rolling mode.
</pre>
<b>solution:</b> use non-rolling mode as there is only 1 node
<pre>
[root@myserver1 ~]# /u01/app/19.0.0/grid/OPatch/opatchauto apply /patch/<u>33182768</u> -nonrolling
</pre>

***

</details>