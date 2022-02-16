* reference: https://oracle-base.com/articles/misc/email-from-oracle-plsql
* required ACL
  <pre>
  ### check before action
  select * from dba_network_acls;                                                                        ### the existing host and its assigned xml
  select * from dba_network_acl_privileges;                                                              ### the xml and its assigned schema(s)

  ### add priviledge if a host is already assigned to any xml
  BEGIN
    DBMS_NETWORK_ACL_ADMIN.add_privilege (
      acl         => 'acl_file.xml',
      principal   => '<u>email_user</u>',
      is_grant    => TRUE,
      privilege   => 'connect',
      position    => NULL,
      start_date  => NULL,
      end_date    => NULL);
    COMMIT;
  END;
  / 

  ### if the ACL xml hasn't been created
  ### if try to assign a assigned host to another xml, it will replace the original. be aware.
  dbms_network_acl_admin.create_acl
  dbms_network_acl_admin.assign_acl
  </pre>

* required procedure  
  <pre>
  CREATE OR REPLACE PROCEDURE send_mail (p_to        IN VARCHAR2,
                                         p_subject   IN VARCHAR2,
                                         p_message   IN VARCHAR2,
                                         p_from      IN VARCHAR2 DEFAULT '<u>oracle@myhost.local</u>',           ### if uncertain, recommended: mutt sender
                                         p_smtp_host IN VARCHAR2 DEFAULT '<u>smtpname.local'</u>,                ### if uncertain, recommended: /etc/postfix/main.cf >> relayhost
                                         p_smtp_port IN NUMBER DEFAULT 25)
  AS
    l_mail_conn   UTL_SMTP.connection;
  BEGIN
    l_mail_conn := UTL_SMTP.open_connection(p_smtp_host, p_smtp_port);
    UTL_SMTP.helo(l_mail_conn, p_smtp_host);
    UTL_SMTP.mail(l_mail_conn, p_from);
    UTL_SMTP.rcpt(l_mail_conn, p_to);
  
    UTL_SMTP.open_data(l_mail_conn);
    
    UTL_SMTP.write_data(l_mail_conn, 'Date: ' || TO_CHAR(SYSDATE, 'DD-MON-YYYY HH24:MI:SS') || UTL_TCP.crlf);
    UTL_SMTP.write_data(l_mail_conn, 'To: ' || p_to || UTL_TCP.crlf);
    UTL_SMTP.write_data(l_mail_conn, 'From: ' || p_from || UTL_TCP.crlf);
    UTL_SMTP.write_data(l_mail_conn, 'Subject: ' || p_subject || UTL_TCP.crlf);
    UTL_SMTP.write_data(l_mail_conn, 'Reply-To: ' || p_from || UTL_TCP.crlf || UTL_TCP.crlf);
    
    UTL_SMTP.write_data(l_mail_conn, p_message || UTL_TCP.crlf || UTL_TCP.crlf);
    UTL_SMTP.close_data(l_mail_conn);
  
    UTL_SMTP.quit(l_mail_conn);
  END;
  /
  </pre>

* usage
  <pre>
  BEGIN
    send_mail(p_to        => '<u>recipient@email.local</u>',
              p_subject   => '<u>Test Message</u>',
              p_message   => '<u>This is a test message.</u>');
  END;
  /
  </pre>