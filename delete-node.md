1. delete database instance
   <pre>
   [oracle@any] dbca
     <i>unable to copy the file from /etc/oratab to /tmp/oratab</i>        ### safe to ignore
   </pre>
   * delete offline instance
     <pre>
     [grid@node1] srvctl status database -d TESTPD
     [grid@node1] srvctl remove instance -db TESTPD -instance TESTPD2
     </pre>
2. delete oracle home
   <pre>
   [oracle@node2 ~]# export CV_ASSUME_DISTID=OEL7.8
   [oracle@node2 ~]# /u01/app/oracle/product/19.0.0/dbhome_1/deinstall/deinstall -local
   </pre>
3. delete grid home
   <pre>
   [root@node2 ~]# crsctl stop crs
   [grid@node2 ~]# /u01/app/19.0.0/grid/deinstall/deinstall -local
   </pre>
4. delete node
   <pre>
   [root@node1 ~]# crsctl delete node -n node2
   [grid@node1 ~]# cluvfy stage -post nodedel -n node2 -verbose
   [grid@node1 ~]# srvctl stop vip -vip node2-vip.liam.local
   [root@node1 ~]# srvctl remove vip -vip node2-vip.liam.local
   [root@node1 ~]# srvctl modify asm -count 2                       ### Doc ID 2812093.1
   </pre>