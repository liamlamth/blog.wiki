* config file: <code>/etc/postfix/main.cf</code>
<table>
  <tr>
    <th>purpose</th>
    <th>configuration</th>
  </tr>
  <tr valign="top">
    <td>internal server transfer</td>
    <td>
    transport_maps = hash:/etc/postfix/transport
<pre>
abc.liamlamth.com.hk         smtp:hk.liamlamth.com.cn:25
liamlamth.local              smtp:liamlamth.gpch.local:25
</pre>
    </td>
  </tr>
  <tr valign="top">
    <td>
    tamper mail; orbr>
    redirect mail
    </td>
    <td>
    header_checks = regexp:/etc/postfix/header_checks
<pre>
/.*From:.*oringal@liamlamth.com.*/ REDIRECT new@liamlamth.com
</pre>
    </td>
  </tr>
  <tr valign="top">
    <td>add bcc to all mail</td>
    <td>
    always_bcc = internal_backup@backup.liamlamth.com
    </td>
  </tr>
  <tr valign="top">
    <td>add bcc to some mail</td>
    <td>
    sender_bcc_maps = hash:/etc/postfix/sender_bcc_maps
<pre>
liam.lamth@nt.liamlamth.com backup@nt.liamlamth.com
liam.lamth@kn.liamlamth.com backup@kn.liamlamth.com
</pre>
    </td>
  </tr>
</table>

* [[ postfix error ]]