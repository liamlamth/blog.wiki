* re-generate .db file: <code>postmap <u>./transport</u></code>

<details>
<summary>mail for <u>x.domain.com</u> loops back to myself</summary>
  
* <b>solution</b>:
<pre>
$ vi /etc/postfix/transport
  <i>...
  <del>x.domain.com     smtp:x.domain.com:25</del>
  y.domain.com     smtp:y.domain.com:25
  z.domain.com     smtp:z.domain.com:25
  ...</i>
</pre>
</details>
<details>
<summary>Relay access denied</summary>
  
> <u>maildm.example.local</u> #554 5.7.1 &lt;<u>liam@x.domain.com</u>>: Relay access denied  
* <b>solution</b>: /etc/postfix/main.cf >> relayhost entry is corrupted, remove the corrupted character e.g. ^M
</details>