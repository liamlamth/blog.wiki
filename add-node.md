* reference:  
  i)  https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/adding-and-deleting-cluster-nodes.html  
  ii) https://dbaclass.com/article/how-to-add-a-node-in-oracle-rac-19c/
1. prepare os step and stop in (4) install grid  
   [[ building rac ]]
2. verify the hardware and operating system installations
   <pre>
   [grid@node1 ~]# cluvfy comp peer -n node2
   </pre>
3. extend grid home and add asm instance
   <pre>
   [grid@node1 ~]# export DISPLAY=192.168.10.2:0.0
   [grid@node1 ~]# $GRID_HOME/gridSetup.sh
   </pre>
3. extend oracle home
   <pre>
   [oracle@node1 ~]# export DISPLAY=192.168.10.2:0.0
   [oracle@node1 ~]# export CV_ASSUME_DISTID=OEL7.8
   ## to bypass ssh bug INS-06006, temporarily changing scp
     [oracle@node1 ~]# mv /usr/bin/scp /usr/bin/scp.orig
     [oracle@node1 ~]# vi /usr/bin/scp
       <i>/usr/bin/scp.orig -T $*</i>
     [oracle@node1 ~]# chmod 555 /usr/bin/scp
   [oracle@node1 ~]# $ORACLE_HOME/addnode/addnode.sh "CLUSTER_NEW_NODES={node2}"
     [oracle@node1 ~]# mv /usr/bin/scp.orig /usr/bin/scp
   </pre>
4. add database instance
   <pre>
   [oracle@node1 ~]# export DISPLAY=192.168.10.2:0.0
   [oracle@node1 ~]# export CV_ASSUME_DISTID=OEL7.8
   [oracle@node1 ~]# dbca
   </pre>

* error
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
  
  <b>solution: </b> create crsgenconfig_params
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
  <b>comment: </b>likely abnormal behavior, subsequence action/management may lead to dead end
  </details>
  <details>
  <summary>CRS-1705: Found 0 configured voting files but 1 voting files are required, terminating to ensure data integrity</summary>
  
  <b>comment: </b> Doc ID 2789052.1 does not work, this is a dead end
  </details>