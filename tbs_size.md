* can be used for mutt
<pre>
set pagesize 60
set linesize 160
set feedback off
set markup HTML on
set termout off

col DATABASE_NAME       heading 'Database|Name'                         for a10 word_wrapped
col TABLESPACE_NAME     heading 'Tablespace Name'                       for a18 word_wrapped
col FILE_NAME           heading 'File Name'                             for a50 word_wrapped
col USED_GB             heading 'File Size|(GB)'        justify right   for 999999.99
col MAX_GB              heading 'MAX SIZE|(GB)'         justify right   for 999999
col FREE_P              heading 'Free|(%)'              justify right   for 990.0
col AUTOEXTENSIBLE      heading 'Auto|Extend'                           for a6
col STATUS              heading 'Status'                                for a10
col today       new_value date
col name        new_value dbname

select to_char(sysdate, 'YYYY-MM-DD') today from dual;
select name from v$database;
ttitle center '***** Tablespace Storage Information Report *****' skip1 -
       center '*****      for ' dbname ' on ' date '      *****' skip 2
set termout on

select  b.name database_name, a.tablespace_name, 
        decode(count(a.file_name), 1, min(a.file_name), '2+ Files') file_name,
        to_char(round(sum(a.bytes)/1024/1024/1024,2),9999990.99) used_gb,
        round(sum(a.maxbytes)/1024/1024/1024) max_gb,
        to_char(round((1-sum(bytes)/sum(a.maxbytes))*100,1),990.9) free_p,
        a.autoextensible,
        a.status
from cdb_data_files a
left join v$containers b on a.con_id=b.con_id
group by b.name, a.tablespace_name, a.autoextensible, a.status, a.con_id
order by a.con_id, (1-sum(bytes)/sum(a.maxbytes));

set markup HTML off
exit
</pre>