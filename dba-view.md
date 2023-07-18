### sql
<pre>
set pages 999
-- 1920
set lin 237
</pre>
##### top run time session/sql
<pre>
col INST_ID format a7
col INST_ID format 99999
col SID format a5
col SID format 99999
col PROGRAM format a30
col OSUSER format a10
col USERNAME format a10
col WAIT_CLASS format a10
col STATE format a25
col EVENT format a25
col RUNT format a10
col SQL_ID format a15
col SQL_TEXT format a65

select distinct ss.inst_id, ss.sid, ss.serial#, ss.program
--             ,ss.process, ss.machine
               ,ss.osuser, ss.username, ss.wait_class, ss.state, ss.event
               ,case when ss.last_call_et >= 86400 then 'DAYS' 
                     else to_char(to_date(ss.last_call_et,'sssss'), 'HH24:MI:SS') 
                     end runt
               ,ss.sql_id
               ,substr(q.sql_text,0,80) sql_text
from        gv$session ss
left join   gv$sql q on ss.inst_id=q.inst_id and ss.sql_id=q.sql_id
where       ss.username is not null
        and ss.username <> 'SYS'
        and ss.status = 'ACTIVE'
        and ss.audsid <> userenv('SESSIONID') 
order by runt desc;
</pre>

##### top cpu usage session/sql
<pre>
select  distinct ss.sid, ss.serial#, ss.program, ss.osuser
                ,st.value/100 cpu_usage_sec
                ,q.sql_id, substr(q.sql_text,0,80) sql_text
from    gv$session ss 
inner join  gv$sesstat st on ss.inst_id = st.inst_id and ss.sid = st.sid
inner join  gv$statname sn on st.inst_id = sn.inst_id and st.statistic# = sn.statistic#
left join   gv$sql q on ss.inst_id = q.inst_id and ss.sql_id = q.sql_id
where   sn.name like '%CPU used by this session%'
    and ss.username is not null
    and ss.username <> 'SYS'
    and ss.status = 'ACTIVE'
    and st.value > 0
order by cpu_usage_sec desc;
</pre>

##### blocking
<pre>
-- the blocker sql may not be the blocking sql
select level, lpad(' ', (level-1)*2, ' ') || osuser as osuser
      ,ss.username, ss.sid, ss.serial#, ss.program
--    ,ss.lockwait, ss.status, ss.machine                       --v$lock.kaddr
      ,ss.sql_id,substr(q.sql_text,0,80) sql_text
from   gv$session ss
left join gv$sql q on ss.inst_id = q.inst_id and ss.sql_id = q.sql_id
where  level > 1
or     exists (select 1
               from   gv$session
               where  blocking_session = ss.sid)
connect by prior ss.sid = ss.blocking_session
start with ss.blocking_session is null;
</pre>

##### sql body
<pre>
select  q.sql_id, q.sql_fulltext
      , elapsed_time*0.000001 elapsed_sec, is_bind_aware, is_bind_sensitive, is_shareable
      , executions, fetches 
from    gv$sql q
where   q.sql_id = '<u>3dncf7kz8thua</u>';
--v$sql          -- recommended: faster and no share pool latch. sql body may be incomplete
--v$sqlarea      -- v$sql groupped by hash_valuem sql_id. sql body may be incomplete
--v$sql_text     -- separate sql body into pieces
</pre>

##### session sql history
<pre>
select      a.*, b.sql_fulltext
from        ( select max(sample_id) last_id,max(sample_time) last_time, sql_id
              from v$active_session_history 
              where session_id = '450' and session_serial# = '23929' 
              group by sql_id ) a
left join   ( select sql_id, sql_fulltext, row_number() over (partition by sql_id order by sql_id) as r_num 
              from v$sql) b on a.sql_id = b.sql_id
where       r_num = 1
order by a.last_time desc;
</pre>

##### top temp tablespace usage sql
<pre>
select  temp_space_allocated,sql_id,
        a.* 
from    dba_hist_active_sess_history a 
where   temp_space_allocated is not null
and     to_char(cast(sample_time as date),'yyyymmdd') = '20220511'
order by 1 desc;
</pre>

### statistics
##### historical cpu utilization
<pre>
select  a.snap_id, to_char(b.begin_interval_time,'YYYY-MM-DD HH24') start_t, to_char(b.end_interval_time,'YYYY-MM-DD HH24') end_t,
        a.minval, to_char(a.maxval,'990.00') maxval, to_char(a.average,'990.00') average
from dba_hist_sysmetric_summary a
left join dba_hist_snapshot b on a.snap_id = b.snap_id
where   metric_name = 'Host CPU Utilization (%)' 
order by 1 asc;
</pre>

##### table size (included lob)
<pre>
select  sum(bytes)/1024/1024/1024 size_in_gb
from    user_segments
where   segment_name = '<u>MY_TABLE</u>'
    or  segment_name in ( select segment_name
                          from   user_lobs
                          where  table_name = '<u>MY_TABLE</u>'
                          union
                          select index_name
                          from   user_lobs
                          where  table_name = '<u>MY_TABLE</u>'
        );
</pre>

##### most used table
<pre>
select  object_name, count (*)
from    v$sql_plan
where   operation = 'TABLE ACCESS'
group by object_name
order by count (*) desc;

select rownum rn, t.*
  from ( select stat.object_name, sum(value) total
         from v$segment_statistics stat
        where owner = '<u>OWNER</u>'
          and stat.object_type in ( 'TABLE', 'TABLE PARTITION' )
          and stat.statistic_name in ( 'logical reads', 'pptimized physical reads', 'physical read requests', 'physical reads', 'physical reads direct',
          'physical write requests', 'physical writes', 'physical writes direct' )
        group by object_name
        order by sum(value) desc
        fetch first 50 rows only) t;
</pre>