#### network setup
<pre>
[root@node1 ~] nmcli connection add type bond con-name bond0 ifname bond0 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno1</u>,primary_reselect=better"
[root@node1 ~] nmcli connection add type bond con-name bond1 ifname bond1 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno2</u>,primary_reselect=better"

[root@node1 ~] nmcli connection modify bond0 ipv4.addresses '<u>192.168.1.101/24</u>'
[root@node1 ~] nmcli connection modify bond0 ipv4.gateway '<u>192.168.1.254</u>'
[root@node1 ~] nmcli connection modify bond0 ipv4.dns '<u>192.168.1.25</u>'
[root@node1 ~] nmcli connection modify bond0 ipv4.dns-search '<u>mynet.local</u>'
[root@node1 ~] nmcli connection modify bond0 ipv4.method manual
[root@node1 ~] nmcli connection modify bond1 ipv4.addresses '<u>10.0.0.101/24</u>'
[root@node1 ~] nmcli connection modify bond1 ipv4.method manual

[root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port1 ifname <u>eno1</u> master bond0
[root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port2 ifname <u>eno3</u> master bond0
[root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port1 ifname <u>eno2</u> master bond1
[root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port2 ifname <u>eno4</u> master bond1

[root@node1 ~] nmcli connection up bond0
</pre>
