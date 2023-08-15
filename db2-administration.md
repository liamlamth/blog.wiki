* stop instance
  <pre>
  db2stop force 
  </pre>
* start instance
  <pre>
  ## ipclean
  ## ipclean -c
  db2start
  </pre>
* check instance/db status
  <pre>
  db2pd -
  netstat -na | grep 50001
  db2 get health snapshot for dbm
  db2 list active databases
  db2 list db directory
  </pre>
* log
  <pre>
  /db2home/db2inst1/sqllib/db2dump/db2diag.log
  </pre>
  </pre>
  <pre>
  db2 get db cfg for <u>dbname</u> | grep "Path to log files"
  db2 get db cfg for <u>dbname</u> | grep "First log archive"
  </pre>
* kill connection
  <pre>
  db2 connect to <u>dbname</u>
  db2 force application all
  </pre>
  <pre>
  db2 list applications | grep LIAMDB1 | awk '{print $3}'
  db2 "force application ( 34315,34499 )"
  </pre>
  <pre>
  db2 deactivate db <u>dbname</u>
  </pre>
  * will be automatically activated if any connection
* stop incoming connection
  <pre>
  db2set -null db2comm
  db2set db2comm=tcpip
  </pre>
  * restart instance to kill existing application
  <pre>
  db2 connect to <u>dbname</u>
  db2 quiesce db immediate
  </pre>