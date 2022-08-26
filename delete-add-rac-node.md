#### delete error
<details>
<summary>CRS-4662</summary>

<pre>
[root@node1 grid]# crsctl delete node -n node2
CRS-4662: Error while trying to delete node node2.
CRS-4000: Command Delete failed, or completed with errors.
</pre>
solution: restart the running node (node1)
</details>

#### add node error
<details>
<summary>CLSRSC-571</summary>

<pre>
[root@node2 ~]# /u01/app/19.0.0/grid/root.sh
oracle.ops.mgmt.cluster.ClusterException: scp: /u01/app/19.0.0/grid/crs/install/crsgenconfig_params: No such file or directory

2022/01/01 12:00:00 CLSRSC-180: An error occurred while executing the command '/u01/app/19.0.0/grid/bin/cluutil -copy -sourcefile /u01/app/19.0.0/grid/crs/install/crsgenconfig_params -fromnodesfile /tmp/umA1EWm82A -destfile /u01/app/19.0.0/grid/crs/install/crsgenconfig_params -nodelist node2'
2022/01/01 12:00:00 CLSRSC-571: failed to copy file '/u01/app/19.0.0/grid/crs/install/crsgenconfig_params' from node 'node1' to file '/u01/app/19.0.0/grid/crs/install/crsgenconfig_params' on local node
Died at /u01/app/19.0.0/grid/crs/install/crsutils.pm line 15907
</pre>

solution: create crsgenconfig_params
<pre>
[grid@node1 ~]$ cat $GRID_HOME/crs/install/crsconfig_params | grep EXTENDED_CLUSTER_
  <i>EXTENDED_CLUSTER_SITES=testrac-cluster
  EXTENDED_CLUSTER_SITE_GUIDS=</i>
[grid@node1 ~]$ vi $GRID_HOME/crs/install/crsgenconfig_params
  <i>EXTENDED_CLUSTER_SITE_GUIDS=<u>lpd-cluster</u>:<u>9565d70f657a5f82bf72cd2851aaf48e</u></i>
  
</pre>
</details>