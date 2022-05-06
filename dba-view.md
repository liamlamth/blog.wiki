##### top run time session/sql
<pre>
select  ses.sid, ses.serial#, ses.process, ses.machine, ses.program, ses.status 
       ,ses.osuser, nvl(ses.username,'ORACLE PROC') username, ses.event, ses.wait_class
       ,case when ses.last_call_et >= 86400 then 'DAYS' 
             else to_char(to_date(ses.last_call_et,'sssss'), 'HH24:MI:SS') 
             end runt
       ,ses.sql_id
       ,sql.sql_fulltext
from    v$session ses
left join  (select distinct sql_id, dbms_lob.substr(sql_fulltext, 50) sql_fulltext from v$sql ) sql on ses.sql_id=sql.sql_id
where   ses.username is not null
    and ses.status = 'ACTIVE'
    and ses.audsid <> userenv('SESSIONID') 
order by runt desc;
</pre>

##### top cpu usage session/sql
<pre>
select  se.sid, ss.module, ss.status, se.value/100 cpu_usage_sec, substr(q.sql_text,80) sql_text
from    v$session ss, v$sesstat se, v$statname sn, v$process p, v$sql q
where   se.statistic# = sn.statistic#
    and ss.sql_address = q.address
    and ss.sql_hash_value = q.hash_value
    and name like '%CPU used by this session%'
    and se.sid = ss.sid
    and ss.username != 'SYS'
    and ss.username is not null
    and ss.status = 'ACTIVE'
    and ss.paddr = p.addr
    and value > 0
order by se.value desc;
</pre>

##### sql body
<pre>
select  sql.sql_id, sql.sql_fulltext
      , elapsed_time*0.000001 elapsed_sec, is_bind_aware, is_bind_sensitive, is_shareable
      , executions, fetches 
from    v$sql sql
where   sql.sql_id = '3dncf7kz8thua';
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

##### table size (included lob)
<pre>
select  sum(bytes)/1024/1024/1024 size_in_gb
from    user_segments
where   segment_name = 'CLIENT_DOCUMENT_DETAILS'
    or  segment_name in ( select segment_name
                          from   user_lobs
                          where  table_name = 'CLIENT_DOCUMENT_DETAILS'
                          union
                          select index_name
                          from   user_lobs
                          where  table_name = 'CLIENT_DOCUMENT_DETAILS'
        );
</pre>