* reference: https://oracle-base.com/articles/misc/email-from-oracle-plsql
* required ACL
  <pre>
  ### check before action
  select * from dba_network_acls;                                                                         ### the existing host and its assigned xml
  select * from dba_network_acl_privileges;                                                               ### the xml and its assigned schema(s)

  ### add priviledge if a host is already assigned to any xml
  begin
    dbms_network_acl_admin.add_privilege (
      acl         => 'acl_file.xml',
      principal   => '<u>email_user</u>',
      is_grant    => true,
      privilege   => 'connect',
      position    => null,
      start_date  => null,
      end_date    => null);
    commit;
  end;
  / 

  ### if the ACL xml hasn't been created
  ### if try to assign a assigned host to another xml, it will replace the original. be aware.
  dbms_network_acl_admin.create_acl
  dbms_network_acl_admin.assign_acl
  </pre>

* required procedure  
  <pre>
  create or replace procedure send_mail (p_to        in varchar2,
                                         p_subject   in varchar2,
                                         p_message   in varchar2,
                                         p_from      in varchar2 default '<u>oracle@myhost.local</u>',           ### if uncertain, recommended: mutt sender
                                         p_smtp_host in varchar2 default '<u>smtpname.local'</u>,                ### if uncertain, recommended: /etc/postfix/main.cf >> relayhost
                                         p_smtp_port in number default 25)
  as
    l_mail_conn   utl_smtp.connection;
  begin
    l_mail_conn := utl_smtp.open_connection(p_smtp_host, p_smtp_port);
    utl_smtp.helo(l_mail_conn, p_smtp_host);
    utl_smtp.mail(l_mail_conn, p_from);
    utl_smtp.rcpt(l_mail_conn, p_to);
  
    utl_smtp.open_data(l_mail_conn);
    
    utl_smtp.write_data(l_mail_conn, 'Date: ' || to_char(sysdate, 'DD-MON-YYYY HH24:MI:SS') || utl_tcp.crlf);
    utl_smtp.write_data(l_mail_conn, 'To: ' || p_to || utl_tcp.crlf);
    utl_smtp.write_data(l_mail_conn, 'From: ' || p_from || utl_tcp.crlf);
    utl_smtp.write_data(l_mail_conn, 'Subject: ' || p_subject || utl_tcp.crlf);
    utl_smtp.write_data(l_mail_conn, 'Reply-To: ' || p_from || utl_tcp.crlf || utl_tcp.crlf);
    
    utl_smtp.write_data(l_mail_conn, p_message || utl_tcp.crlf || utl_tcp.crlf);
    utl_smtp.close_data(l_mail_conn);
  
    utl_smtp.quit(l_mail_conn);
  end;
  /
  </pre>

* usage
  <pre>
  begin
    send_mail(p_to        => '<u>recipient@email.local</u>',
              p_subject   => '<u>Test Message</u>',
              p_message   => '<u>This is a test message.</u>');
  end;
  /
  </pre>