### operation
* login
  <pre>
  isql -U<u>sa_name</u> -P<u>password</u> -S<u>master_db_name</u> -w999
  </pre>
* shutdown: <code>shutdown <u>sid</u> with nowait</code>
* check session: <code>sp_who</code>
* kill session (check with <code>sp_who</code>): <code>kill <u>spid#</u></code>
* clear transaction log (kill all running sql): <code>dump tran <u>database_name</u> with truncate_only</code>

### system report
* check memory: <code>sp_configure memory</code>
* check all size
  <pre>
  select convert(char(20),db_name(u.dbid)) "Database", u.segmap,
  	 case when u.segmap&4=0 then "Data_Only" when u.segmap=4 then "Log_Only" else "Data_And_Log" end "Contents",
  	 convert(numeric(9,2),sum(u.size)/1024.0/1024.0*@@pagesize) "Frag_MB",
  	 convert(numeric(9,2),(sum(curunreservedpgs(u.dbid, u.lstart,u.unreservedpgs))/1024.0/1024.0)*(@@pagesize)) "Free_MB",
  	 convert(numeric(5,2),sum(curunreservedpgs(u.dbid, u.lstart,u.unreservedpgs))/1.0/sum(u.size)*100.0) "Free_Pct"
  from   master.dbo.sysdevices d 
  left outer join master.dbo.sysusages u on d.low <= (u.size+u.vstart) and d.high >= (u.size+u.vstart-1)
  where    d.status&2=2
  group by convert(char(20),db_name(u.dbid)), u.segmap, 
           case when u.segmap&4=0 then "Data_Only" when u.segmap=4 then "Log_Only" else "Data_And_Log" end
  order by 1,2,3
  </pre>
* check transaction log size  
  * **present database**: <code>dbcc checktable(syslogs)</code>  
  * **all database**:  
    <pre>
    select db_name(d.dbid) as db_name,
           ceiling(100 * (1 - 1.0 * sum(case when u.segmap != 4 then curunreservedpgs(u.dbid, u.lstart, u.unreservedpgs) end) / sum(case when u.segmap != 4 then u.size end))) as data_used_pct,
           ceiling(sum(case when u.segmap = 4 then u.size/1048576.*@@maxpagesize end)) as log_size,
           ceiling(sum(case when u.segmap = 4 then u.size/1048576.*@@maxpagesize end) - lct_admin("logsegment_freepages",d.dbid)/1048576.*@@maxpagesize) as log_used,
           ceiling(100 * (1 - 1.0 * lct_admin("logsegment_freepages",d.dbid) / sum(case when u.segmap in (4, 7) then u.size end))) as log_used_pct 
    from master..sysdatabases d, master..sysusages u
    where u.dbid = d.dbid  and d.status not in (256,4096)
    group by d.dbid
    order by db_name(d.dbid)
    </pre>
###
* extend transaction log size: <code>alter database <u>user_db</u> log on gl_dblog1 = "<u>1000M</u>"</code>  (it is add a 1000MB instead of add to 1000MB)