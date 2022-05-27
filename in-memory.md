#### enable parameter
<code>alter system set inmemory_size = <u>10G</u> scope=spfile;</code>
* im in each nodes is suggested to set as the same
* total IM of each pdbs can be larger than cdb, but it will cause a situation that a pdb is excessively taking another pdb in-memory
* parameter sga_target must be set (otherwise ORA-04031)
* parameter sga_target must be larger than inmemory (otherwise ORA-00821)
* actual size for im-store = inmemory-size x70%(other 30% will be used for metadata)
* taken im-size after compressed (default), reference only: 55% ~ 16% of table size
* increase in-memory size does not require restarting database

#### im view
<pre>
select pool, alloc_bytes/1024/1024/1024 allocated_gb, used_bytes/1024/1024/1024 used_gb from v$inmemory_area;
select * from v$im_segments;
</pre>

#### populate im column store
<pre>
alter tablespace ts_data default inmemory;
alter table <u>my_tables</u> inmemory priority high;
</pre>
* or