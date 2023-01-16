##### delete old packages
* https://access.redhat.com/solutions/4011571
  <pre>
  rm -f $(repomanage --old &lt;TARGET_DIR>)
  find &lt;TARGET_DIR> -type f -name \*.rpm | grep -vf <(repomanage --new &lt;TARGET_DIR>) | xargs -I % rm -v %      ### For AppStream repository
  </pre>