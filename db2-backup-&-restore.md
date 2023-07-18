## backup
##### incremental
* configuration
  <pre>
  db2 connect to LIAMDB1
  db2 update db cfg using TRACKMOD YES immediate
  db2 get db cfg show detail| grep TRACKMOD
  </pre>
  *if any session, may need to re-activate the db or kill session to effect
  <pre>
  db2 disconnect all
  db2 deactivate db LIAMDB1
  db2 activate db LIAMDB1
  </pre>
  <pre>
  db2 list applications | grep LIAMDB1 | awk '{print $3}'
  db2 "force application ( 34315,34499 )"
  <pre>
* <code>db2 backup database LIAMDB1 incremental to . compress</code>

## restore

* osuser: <code>db2inst1</code>
<pre>
db2 deactivate <u>DB_Name</u>

# to kill all session in all database. after killed, need to issue restore immediately 
db2 force application all

# timestamp can be found on the backup filename
db2 restore database <u>DB_NAME</u> from <u>/your/path/</u> taken at <u>20230101120000</u> logtarget <u>/your/path</u>

# after restored, copy logtarget file to the archive log directory
# archive log directory: <code>/db2data/<u>db_name</u>/db2inst1/<u>DB_NAME</u>/NODE0000/LOGSTREAM0000/<u>CHG12345</u></code>
db2 rollforward db <u>DB_NAME</u> to end of logs and stop
# db2 utilities show detail

# after roll forward, the database will automatically activate (may be after a short time)
# db2 list active databases
</pre>

