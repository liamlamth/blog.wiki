* stop instance
  <pre>
  db2 force application all
  db2stop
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
  db2 list active databases
  db2 list db directory
  </pre>
* restart db
  <pre>
  db2 disconnect all
  db2 deactivate db LIAMDB1
  db2 activate db LIAMDB1
  </pre>
* log
  <pre>
  /db2home/db2inst1/sqllib/db2dump/db2diag.log
  </pre>
* kill connection
  <pre>
  db2 list applications | grep LIAMDB1 | awk '{print $3}'
  db2 "force application ( 34315,34499 )"
  </pre>