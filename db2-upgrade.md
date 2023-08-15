### 10.5 to 11.1
* https://www.ibm.com/docs/en/db2/11.1?topic=servers-upgrading-db2-server-linux-unix
1. instance owner: /opt/IBM/db2/V11.1/instance/db2ckupgrade <u>dbname1</u> -l /tmp/result.log
   ...
2. instance owner: db2stop
3. root user: /opt/IBM/db2/V11.1/instance/db2iupgrade <u>instname</u>
   * before/after: db2level
4. instance owner: db2start
5. instance owner: db2 upgrade database <u>dbname1</u>  
   ...
6. db2 connect to <u>dbname1</u>  
   db2 "select * from syscat.dbauth"
