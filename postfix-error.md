<details>
<summary>mail for <u>x.domain.com</u> loops back to myself</summary>
  
* <b>solution</b>: <code>myhostname</code> should not be the same as other parameter, such as <code>relay_domain</code>, <code>transport_map</code>
</details>

<details>
<summary>Relay access denied</summary>
  
> <u>maildm.example.local</u> #554 5.7.1 &lt;<u>liam@x.domain.com</u>>: Relay access denied  
* <b>solution</b>: /etc/postfix/main.cf >> relayhost entry is corrupted, remove the corrupted character e.g. ^M
</details>