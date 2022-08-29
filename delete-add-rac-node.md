#### delete error
oora.asmgroup still referencing the old node (Doc ID 2812093.1): it is normal when it has 2
<pre>
[root@<HOST_NAME>03 ~]# srvctl config asm
ASM home: <CRS home>
Password file: +DBFSX6_DG/orapwASM
Backup of Password file: +DBFS_DG/orapwASM_backup
ASM listener: LISTENER
ASM instance count: ALL
Cluster ASM listener: ASMNET1LSNR_ASM

▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬

[root@<HOST_NAME>03 ~]# srvctl config asm -a
ASM home: <CRS home>
Password file: +DBFSX6_DG/orapwASM
Backup of Password file: +DBFS_DG/orapwASM_backup
ASM listener: LISTENER
ASM is enabled.
ASM is individually enabled on nodes:
ASM is individually disabled on nodes:
ASM instance count: ALL
Cluster ASM listener: ASMNET1LSNR_ASM

▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬

[root@<HOST_NAME>03 ~]# srvctl modify asm -count 2

▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬

[root@<HOST_NAME>03 ~]# srvctl config asm -a
ASM home: <CRS home>
Password file: +DBFSX6_DG/orapwASM
Backup of Password file: +DBFS_DG/orapwASM_backup
ASM listener: LISTENER
ASM is enabled.
ASM is individually enabled on nodes:
ASM is individually disabled on nodes:
ASM instance count: 2
Cluster ASM listener: ASMNET1LSNR_ASM

▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬

[root@<HOST_NAME>03 ~]# crsctl stat res -w 'RESOURCE_GROUP co asmgroup' -t
--------------------------------------------------------------------------------
Name Target State Server State details
--------------------------------------------------------------------------------
Cluster Resources
--------------------------------------------------------------------------------
ora.ASMNET1LSNR_ASM.lsnr(ora.asmgroup)
3 ONLINE ONLINE <HOST_NAME>03 STABLE
4 ONLINE ONLINE <HOST_NAME>04 STABLE
ora.DATAX6_CA03.dg(ora.asmgroup)
3 ONLINE ONLINE <HOST_NAME>03 STABLE
4 ONLINE ONLINE <HOST_NAME>04 STABLE
ora.DBFSX6_DG.dg(ora.asmgroup)
3 ONLINE ONLINE <HOST_NAME>03 STABLE
4 ONLINE ONLINE <HOST_NAME>04 STABLE
ora.RECOX6_CA03.dg(ora.asmgroup)
3 ONLINE ONLINE <HOST_NAME>03 STABLE
4 ONLINE ONLINE <HOST_NAME>04 STABLE
ora.asm(ora.asmgroup)
3 ONLINE ONLINE <HOST_NAME>03 Started,STABLE
4 ONLINE ONLINE <HOST_NAME>04 Started,STABLE
ora.asmnet1.asmnetwork(ora.asmgroup)
3 ONLINE ONLINE <HOST_NAME>03 STABLE
4 ONLINE ONLINE <HOST_NAME>04 STABLE
--------------------------------------------------------------------------------
</pre>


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

2022/01/01 12:00:00 CLSRSC-180: An error occurred while executing the command '/u01/app/19.0.0/grid/bin/cluutil 
                                -copy -sourcefile /u01/app/19.0.0/grid/crs/install/crsgenconfig_params -fromnodesfile 
                                /tmp/umA1EWm82A -destfile /u01/app/19.0.0/grid/crs/install/crsgenconfig_params -nodelist node2'
2022/01/01 12:00:00 CLSRSC-571: failed to copy file '/u01/app/19.0.0/grid/crs/install/crsgenconfig_params' from node 'node1' 
                                to file '/u01/app/19.0.0/grid/crs/install/crsgenconfig_params' on local node
Died at /u01/app/19.0.0/grid/crs/install/crsutils.pm line 15907
</pre>

solution: create crsgenconfig_params
<pre>
[root@node1 ~]$ crsctl query cluster site -all
  Site 'testrac-cluster' identified by GUID '9565d70f657a5f82bf72cd2851aaf48e' in state 'ENABLED'
  contains nodes 'node1' and no disks can be discovered from this site.
[grid@node1 ~]$ cat $GRID_HOME/crs/install/crsconfig_params | grep EXTENDED_CLUSTER_
  <i>EXTENDED_CLUSTER_SITES=testrac-cluster
  EXTENDED_CLUSTER_SITE_GUIDS=</i>
[grid@node1 ~]$ vi $GRID_HOME/crs/install/crsgenconfig_params
  <i>EXTENDED_CLUSTER_SITE_GUIDS=<u>lpd-cluster</u>:<u>9565d70f657a5f82bf72cd2851aaf48e</u></i> 
  
</pre>
</details>