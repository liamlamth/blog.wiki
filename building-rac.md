#### network setup
* dns server
  <pre>
  LPD-SCAN   192.168.1.201
  LPD-SCAN   192.168.1.202
  LPD-SCAN   192.168.1.203
  NODE1-VIP  192.168.1.51
  NODE2-VIP  192.168.1.52
  NODE1      192.168.1.11
  NODE2      192.168.1.12
  </pre>

* server network setup  
  <details>
  <summary>node1</summary>
  <pre>
  [root@node1 ~] nmcli connection add type bond con-name bond0 ifname bond0 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno1</u>,primary_reselect=better"
  [root@node1 ~] nmcli connection add type bond con-name bond1 ifname bond1 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno2</u>,primary_reselect=better"

  [root@node1 ~] nmcli connection modify bond0 ipv4.addresses '<u>192.168.1.11/24</u>'                  ### public ip
  [root@node1 ~] nmcli connection modify bond0 ipv4.gateway '<u>192.168.1.254</u>'
  [root@node1 ~] nmcli connection modify bond0 ipv4.dns '<u>192.168.1.25</u>'
  [root@node1 ~] nmcli connection modify bond0 ipv4.dns-search '<u>mynet.local</u>'
  [root@node1 ~] nmcli connection modify bond0 ipv4.method manual
  [root@node1 ~] nmcli connection modify bond1 ipv4.addresses '<u>10.0.0.11/24</u>'                     ### private ip
  [root@node1 ~] nmcli connection modify bond1 ipv4.method manual

  [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port1 ifname <u>eno1</u> master bond0
  [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port2 ifname <u>eno3</u> master bond0
  [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port1 ifname <u>eno2</u> master bond1
  [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port2 ifname <u>eno4</u> master bond1
  </pre>
  </details>
  <details>
  <summary>node2</summary>
  <pre>
  [root@node2 ~] nmcli connection add type bond con-name bond0 ifname bond0 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno1</u>,primary_reselect=better"
  [root@node2 ~] nmcli connection add type bond con-name bond1 ifname bond1 bond.options "miimon=50,mode=active-backup,use_carrier=1,updelay=5000,downdelay=100,primary=<u>eno2</u>,primary_reselect=better"

  [root@node2 ~] nmcli connection modify bond0 ipv4.addresses '<u>192.168.1.12/24</u>'                  ### public ip
  [root@node2 ~] nmcli connection modify bond0 ipv4.gateway '<u>192.168.1.254</u>'
  [root@node2 ~] nmcli connection modify bond0 ipv4.dns '<u>192.168.1.25</u>'
  [root@node2 ~] nmcli connection modify bond0 ipv4.dns-search '<u>mynet.local</u>'
  [root@node2 ~] nmcli connection modify bond0 ipv4.method manual
  [root@node2 ~] nmcli connection modify bond1 ipv4.addresses '<u>10.0.0.12/24</u>'                     ### private ip
  [root@node2 ~] nmcli connection modify bond1 ipv4.method manual

  [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port1 ifname <u>eno1</u> master bond0
  [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond0-port2 ifname <u>eno3</u> master bond0
  [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port1 ifname <u>eno2</u> master bond1
  [root@node1 ~] nmcli connection add type ethernet slave-type bond con-name bond1-port2 ifname <u>eno4</u> master bond1
  </pre>
  </details>
* os checklist
  <pre>
  ### create lvm: storage, u01
  ### extend swap size
  [root@both ~] sysctl -w vm.swappiness=0
  [root@both ~] echo 'vm.swappiness=0' >> /etc/sysctl.d/99-swappiness.conf
  [root@both ~] systemctl stop firewalld
  [root@both ~] systemctl disable firewalld
  [root@both ~] vi /etc/chrony.conf             ### clock sync
  </pre>
* preinstallation
  <pre>
  ### install preinstallation
  [root@both ~] groupadd --gid 54327 asmdba
  [root@both ~] groupadd --gid 54328 asmoper
  [root@both ~] groupadd --gid 54329 asmadmin
  [root@both ~] useradd --uid 54322 --gid oinstall --groups dba,asmadmin,asmdba,asmoper,racdba grid
  [root@both ~] usermod -a -G asmdba oracle
  [root@both ~] passwd oracle
  [root@both ~] passwd grid

  [root@both ~] vi /etc/security/limits.d/oracle-database-preinstall-19c.conf
    <details><summary>modify body</summary>
    <i>oracle   soft   nofile    1024
    oracle   hard   nofile    65536
    oracle   soft   nproc    16384
    oracle   hard   nproc    16384
    oracle   soft   stack    10240
    oracle   hard   stack    32768
    oracle   hard   memlock    237394652
    oracle   soft   memlock    237394652
    
    grid   soft   nofile    1024
    grid   hard   nofile    65536
    grid   soft   nproc    16384
    grid   hard   nproc    16384
    grid   soft   stack    10240
    grid   hard   stack    32768
    grid   hard   memlock    237394652
    grid   soft   memlock    237394652
  
    # oracle-database-preinstall-19c setting for data soft limit is 'unlimited'
    oracle   soft   data    unlimited

    # oracle-database-preinstall-19c setting for data hard limit is 'unlimited'
    oracle   hard   data    unlimited</i></details>
  </pre>
* multipath
  <pre>
  [root@both ~] yum install device-mapper-multipath
  [root@both ~] mpathconf --enable
  [root@both ~] vi /etc/multipath.conf
    <details><summary>modify body</summary>
    <i>defaults {
            user_friendly_names yes
            find_multipaths yes
    }
  
    devices {
            device {
                    vendor "COMPELNT"
                    product "Compellent Vol"
                    path_grouping_policy multibus
                    path_selector "service-time 0"
                    path_checker tur
                    features "0"
                    hardware_handler "0"
                    prio const
                    failback immediate
                    rr_weight uniform
                    no_path_retry queue
            }
    }

    ### find wwid by 
    ###    1) /usr/lib/udev/scsi_id --whitelisted --replace-whitespace --device=/dev/sdb
    ###    2) in shared device software
    multipaths {
            multipath {
                    wwid 36000d41004a71c00000000000000005e
                    alias TESTRAC_ARCH1
            }
            multipath {
                    wwid 36000d41004a71c00000000000000005f
                    alias TESTRAC_ARCH2
            }
    }</i></details>
  [root@both ~] systemctl start multipathd.service
  [root@both ~] systemctl enable multipathd.service
  </pre>
* oracle asm
  <pre>
  [root@both ~] yum install oracleasm-support                    ### asmlib is not needed in oracle linux
  [root@both ~] oracleasm config -i
    <i>Default user to own the driver interface [grid]:
    Default group to own the driver interface [oinstall]:
    Start Oracle ASM library driver on boot (y/n) [y]:
    Scan for Oracle ASM disks on boot (y/n) [y]:</i>
  [root@both ~] oracleasm init
  
  [root@both ~] oracleasm createdisk TESTRAC_ARCH1 /dev/mapper/TESTRAC_ARCH1
     if error: Unable to open device "/dev/mapper/TESTRAC_ARCH1": Device or resource busy
  /usr/sbin/asmtool -C -l /dev/oracleasm -n TESTRAC_ARCH2 -s /dev/mapper/TESTRAC_ARCH2 -a force=yes
  </pre>

  