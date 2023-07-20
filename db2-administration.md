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