## backup
* the database should not have existing sessions
* both full and incremental backup history can be housekept: 
  <pre>db2 prune history <u>20230631</u> and delete</pre>
* incremental configuration  
  --> if any session, may need to restart the db to effect
  <pre>
  db2 connect to <u>LIAMDB1</u>
  db2 update db cfg using TRACKMOD YES immediate
  db2 get db cfg show detail| grep TRACKMOD
  </pre>
* backup
  <pre>db2 backup database <u>LIAMDB1</u> <u><i>incremental</i></u> to <u>/your/path/</u> compress</pre>

## restore

* the database should not have existing sessions
* if application is killed, it may reconnect very quickly. issue restore command asap
* timestamp can be found in the backup filename
* for incremental backup, check the required full and incremental backup in the backup file directory/
  <pre>db2ckrst -d <u>LIAMDB1</u> -t <u>20230701010000</u></pre>
1. <pre>db2 restore database <u>LIAMDB1</u> from <u>/your/path/</u> <u><i>into LIAMDB2</i></u> taken at <u>20230701010000</u> logtarget <u>/your/path</u></pre>
   <pre>
   db2 restore database <u>LIAMDB1</u> <u><i>incremental automatic</i></u> from <u>/your/path/</u> <u><i>into LIAMDB2</i></u> taken at <u>20230701010000</u> logtarget <u>/your/path</u> <u><i>redirect generate script LIAMDB1_gs.clp</i></u>
   vi <u><i>LIAMDB1_gs.clp</i></u>
   db2 -tvf <u><i>LIAMDB1_gs.clp</i></u>
   </pre>
2. copy logtarget file to the archive log directory
   * archive log directory: <code>/db2data/<u>db_name</u>/db2inst1/<u>LIAMDB1</u>/NODE0000/LOGSTREAM0000/<u>CHG12345</u></code>
3. db2 rollforward db <u>LIAMDB2</u> to end of logs and stop
   * after roll forward, the database will automatically activate (may be after a short time)
</pre>

