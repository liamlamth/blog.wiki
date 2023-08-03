### operation
* log path: <code>$SYBASE/$SYBAsE_ASE/install/</code>
* login: <code>isql -U<u>sa_name</u> -P<u>password</u> -S<u>master_db_name</u> -w999</code>
* startup: <code>$SYBASE/$SYBASE_ASE/bin/startserver -f $SYBASE/$SYBAsE_ASE/install/RUN_<u>serverName</u></code>
* shutdown: <code>shutdown with nowait</code>
* check session: <code>sp_who</code>
* kill session (check with <code>sp_who</code>): <code>kill <u>spid#</u></code>
* clear transaction log (kill all running sql): <code>dump tran <u>database_name</u> with truncate_only</code>

### system report
* check memory: <code>sp_configure memory</code>
* check data and log free size
  <pre>
  select db_name(d.dbid) as db_name,
         convert(numeric(9,2),sum(case when u.segmap != 4 then u.size/1048576.*@@maxpagesize end )) as data_size,
         convert(numeric(9,2),sum(case when u.segmap != 4 then size - curunreservedpgs(u.dbid, u.lstart, u.unreservedpgs) end)/1048576.*@@maxpagesize) as data_used,
         convert(numeric(9,2),100 * (1 - 1.0 * sum(case when u.segmap != 4 then curunreservedpgs(u.dbid, u.lstart, u.unreservedpgs) end) / sum(case when u.segmap != 4 then u.size end))) as data_used_pct,
         convert(numeric(9,2),sum(case when u.segmap = 4 then u.size/1048576.*@@maxpagesize end)) as log_size,
         convert(numeric(9,2),sum(case when u.segmap = 4 then u.size/1048576.*@@maxpagesize end) - lct_admin("logsegment_freepages",d.dbid)/1048576.*@@maxpagesize) as log_used,
         convert(numeric(9,2),100 * (1 - 1.0 * lct_admin("logsegment_freepages",d.dbid) / sum(case when u.segmap in (4, 7) then u.size end))) as log_used_pct 
  from   master..sysdatabases d, master..sysusages u
  where  u.dbid = d.dbid  and d.status not in (256,4096)
  group by d.dbid
  order by db_name(d.dbid)
  </pre>
* check transaction log size in current database: <code>dbcc checktable(syslogs)</code>

###
* extend transaction log size: <code>alter database <u>user_db</u> log on gl_dblog1 = "<u>1000M</u>"</code>  (it is add a 1000MB instead of add to 1000MB)

* https://www.dhmarciano.com/node/19