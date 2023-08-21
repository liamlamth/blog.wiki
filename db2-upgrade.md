### 10.5 to 11.1
* https://www.ibm.com/docs/en/db2/11.1?topic=servers-upgrading-db2-server-linux-unix
1. instance owner: /opt/IBM/db2/V11.1/instance/db2ckupgrade <u>dbname1</u> -l /tmp/result.log
   ...
2. instance owner: db2stop
3. root user: /opt/IBM/db2/V11.1/instance/db2iupgrade <u>db2inst1 </u>
   * before/after: db2level
   * > DBI1124E  Instance db2inst1 cannot be upgraded.  
       \* The instance is still active and the -prepare parameter was not specified.
       \* Upgrading this instance is not supported.                                                                                            
       \* This version of the db2iupgrade command cannot be used to upgrade this instance.
       \* The version of the currently installed product is the same as the version of which the upgrade was being attempted.  
     possible reason: upgrade was done before (may be testing purpose) and incompletely restore back to old version

     check what version the instance is under  
     * <code>/opt/IBM/db2/V10.5/instance/db2ilist</code>
     * <code>/opt/IBM/db2/V11.1/instance/db2ilist</code>
     add and delete the registered
     * <code>/opt/IBM/db2/V10.5/instance/db2iset -a db2inst1</code> 
     * <code>/opt/IBM/db2/V11.1/instance/db2iset -d db2inst1</code>
4. instance owner: db2start
5. instance owner: db2 upgrade database <u>dbname1</u>  
   ...
6. db2 connect to <u>dbname1</u>  
   db2 "select * from syscat.dbauth"
