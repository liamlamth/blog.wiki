<b>source:</b> [oracle-database-in-memory.pdf](https://github.com/liamlamth/blog/files/8783751/oracle-database-in-memory.pdf)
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
* compression
  <table>
  <tr>
    <th>parameter</th>
    <th>effect</th>
  </tr>
  <tr valign="top">
    <td>no memcompress</td>
    <td>no compression</td>
  </tr>
  <tr valign="top">
    <td>memcompress for dml</td>
    <td>minimal compression optimized for dml performance</td>
  </tr>
  <tr valign="top">
    <td>memcompress for query low</td>
    <td>optimized for query performance (default) </td>
  </tr>
  <tr valign="top">
    <td>memcompress for query high</td>
    <td>optimized for query performance as well as space saving</td>
  </tr>
  <tr valign="top">
    <td>memcompress for capacity low</td>
    <td>balanced with a greater bias towards space saving</td>
  </tr>
  <tr valign="top">
    <td>memcompress for capacity high</td>
    <td>optimized for space saving</td>
  </tr>
  </table>
* priority
  <table>
  <tr>
    <th>parameter</th>
    <th>effect</th>
  </tr>
  <tr valign="top">
    <td>critical</td>
    <td>object is populated immediately after the database is opened</td>
  </tr>
  <tr valign="top">
    <td>high</td>
    <td>after critical populated, if space remains available in the im column store</td>
  </tr>
  <tr valign="top">
    <td>medium</td>
    <td>after high populated</td>
  </tr>
  <tr valign="top">
    <td>low</td>
    <td>after medium populated</td>
  </tr>
  <tr valign="top">
    <td>none</td>
    <td>only populated after they are scanned for the first time (default) </td>
  </tr>
  </table>