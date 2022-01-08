<details>
<summary>OUI-67073:UtilSession failed: Prerequisite check "CheckActiveFilesAndExecutables" failed.</summary>
<pre>
Following active executables are not used by opatch process :
/u01/app/19.0.0.0/grid/lib/libclntsh.so.19.1                              #or something else
Following active executables are used by opatch process :
/u01/app/19.0.0.0/grid/lib/libclntsh.so.19.so                             #or something else
[Jan 01, 2022 00:00:00 AM] [SEVERE] OUI-67073:UtilSession failed: Prerequisite check "CheckActiveFilesAndExecutables" failed.
</pre>
<b>solution:</b> restart server. because some process are not released and directly killing process may bring side-effect
<pre>
[root@myserver1 ~]# crsctl stat res -p | grep -i <i>NODE_NAME</i>
[oracle@myserver1 ~]$ dbca -silent -deleteInstance -nodeList <u>NODE_NAME</u> -gdbName <u>DB_NAME</u> -instanceName <u>INST_NAME</u> -sysDBAUserName sys -sysDBAPassword <u>PASSWORD</u>
</pre>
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
[root@myserver1 ~]# crsctl stat res -p | grep -i <i>NODE_NAME</i>
[oracle@myserver1 ~]$ dbca -silent -deleteInstance -nodeList <u>NODE_NAME</u> -gdbName <u>DB_NAME</u> -instanceName <u>INST_NAME</u> -sysDBAUserName sys -sysDBAPassword <u>PASSWORD</u>
</pre>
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
[root@myserver1 ~]# /u01/app/19.0.0/grid/OPatch/opatchauto apply /patch/33182768 -nonrolling
</pre>
</details>