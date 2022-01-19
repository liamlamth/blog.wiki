### common syntax
<table>
  <tr>
    <th>input</th>
    <th>output</th>
  </tr>
  <tr valign="top">
    <td>
<pre>
&lt;details>
&lt;summary>collapsed title&lt;/summary>
description
&lt;/details>
</pre>
    </td>
    <td>
<details>
<summary>collapsed title</summary>
description
</details>
</td>
  </tr>
</table>

### private wording
<table>
  <tr>
    <th>item</th>
    <th>sample format</th>
  </tr>
  <tr valign="top">
    <td>heading</td>
    <td>
<pre>
[root@myserver ~]# ls -lt
[oracle@myserver ~]# lsnrctl reload
or [oracle@myserver ~]# lsnrctl restart
   [oracle@myserver ~]# lsnrctl status
[root@myserver1 ~]# ls -lt
[root@myserver2 ~]# ls -lt
SQL> alter user <u>USERNAME</u> identified by <u>PASSWORD</u>;
</pre>
    </td>
  </tr>
  <tr valign="top">
    <td>name</td>
    <td>
<pre>
vgname
lvname
/mountfolder
<i>PARAMTER_A = somestring</i>                                                   ###comment2
<i>PARAMTER_B = 10</i>
</pre>
    </td>
  </tr>
  <tr valign="top">
    <td>vi</td>
    <td>
<pre>
[oracle@myserver ~]# vi /path/to/file.txt                                 ###comment1
<i>PARAMTER_A = somestring</i>                                                   ###comment2
<i>PARAMTER_B = 10</i>
</pre>
    </td>
  </tr>
  <tr valign="top">
    <td>code block</td>
    <td>
<pre>
<b><i><u>method 1: assign to session</u></i></b>
sql> select * from v$session
sql> select * from v$process
</pre>
    </td>
  </tr>
</table>

<pre>