<details>
<summary>OPATCHAUTO-72050</summary>

<pre>
OPATCHAUTO-72050: System instance creation failed.
OPATCHAUTO-72050: Failed while retrieving system information.
OPATCHAUTO-72050: Please check log file for more details.

2022-01-01 00:00:00,182 SEVERE [1] com.oracle.glcm.patch.auto.db.integration.model.productsupport.topology.TopologyCr
eator - Not able to retrieve system instance details :: Unknown host name in config:shlx13176
</pre>
* '''solution:''' purge remaining data of abandoned node2: shlx13176
<pre>
[root@rhel ~]# crsctl stat res -p | grep -i "node_name"
[oracle@rhel ~]$ dbca -silent -deleteInstance -nodeList <node_name> -gdbName <db_name> -instanceName <instance_name> -sysDBAUserName sys -sysDBAPassword <password>
</pre>
</details>

<details>
<summary>OPATCHAUTO-72141</summary>
<pre>
OPATCHAUTO-72141: Grid patching cannot be performed in rolling mode.
OPATCHAUTO-72141: Grid is installed only on a single node.
OPATCHAUTO-72141: Execute opatchauto in non-rolling mode.
</pre>
* '''solution:''' use non-rolling mode as there is only 1 node
<pre>
[root@rhel ~]# /u01/app/19.0.0/grid/OPatch/opatchauto apply /storage/33182768 -nonrolling
</pre>
</details>