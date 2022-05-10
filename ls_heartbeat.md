<pre>
#DEFINE REGULAR VARIABLES
export ORACLE_HOME=<u>/u01/app/oracle/product/19.0.0/dbhome_1</u>
export PATH=/usr/sbin:/usr/local/bin:$ORACLE_HOME/bin:$PATH
LOG=<u>/operation/log/</u>`basename $0|sed 's/.ksh/.log/'`
NOW=$(expr `date +%H%M` + 0)

#DEFINE TNSNAMES
<u>PRD_SERVER1</u>="<u>dba_user</u>/<u>dba_password</u>@(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=<u>myserver1</u>)(PORT=1521))(CONNECT_DATA=(SERVER=DEDICATED)(SERVICE_NAME=<u>PRD_SERVER1.local</u>)))"
<u>PRD_SERVER2</u>="<u>dba_user</u>/<u>dba_password</u>@(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=<u>myserver2</u>)(PORT=1521))(CONNECT_DATA=(SERVER=DEDICATED)(SERVICE_NAME=<u>PRD_SERVER2.local</u>)))"

<u>AUDIT_SERVER1</u>="<u>dba_user</u>/<u>dba_password</u>@(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=<u>myserver3</u>)(PORT=1521))(CONNECT_DATA=(SERVER=DEDICATED)(SERVICE_NAME=<u>AUDIT_SERVER1.local</u>)))"

#DEFINE ARRAY
#grep all defined tnsnames variable name
DBNAME_AR=$(cat "`realpath $0`" | grep -v "DBNAME_AR" | awk '/DEFINE TNSNAMES/{f=1;next} /DEFINE ARRAY/{f=0} f' | sed -r '/^\s*$/d' | sed 's/=".*//')

#RUN SCRIPT
ACTIVE_DB=`date +"%Y-%m-%d %H:%M Active Database: "`
for eachDBNAME in $DBNAME_AR
do
        declare DBNAME="$eachDBNAME"
        if [ $(echo -e "SELECT '${DBNAME}' DB_NAME, STATUS INST_STATUS, DATABASE_STATUS DB_STATUS FROM V\$INSTANCE;" | sqlplus -s ${!DBNAME} | grep -c "^${DBNAME}.*OPEN.*ACTIVE$") == 1 ]; then
                ACTIVE_DB+="${DBNAME},"
        else
                ACTIVE_DB+="$(printf '_%.0s' $(seq ${#DBNAME})),"
                if [[ $DBNAME =~ ^(<u>AUDIT_SERVER1|AUDIT_SERVER2</u>)$ ]] && [ $NOW -lt 830 -o $NOW -gt 1930 ]; then                               ### daily clone database
                        :
                elif [[ $(date +%Y%m%d) == '<u>20220101</u>' ]] && [[ $DBNAME =~ (<u>AUDIT_SERVER1|AUDIT_SERVER2</u>) ]]; then                             ### temporarily ignore
                        :
                else
                        ABNORMAL_DB+="${DBNAME},"
                fi
        fi
done

#ADDITIONAL HANDLING
if [ $(ssh <u>192.168.2.1</u> "ssh <u>192.168.3.1</u> ps -ef | grep -c pmon_<u>AUDIT_SERVER3</u>") == 1 ]; then                                                   ### jump host
        ACTIVE_DB+="<u>AUDIT_SERVER3</u>,"
else
        ACTIVE_DB+="$(printf ' %.0s' $(seq ${#DBNAME})),"
        ABNORMAL_DB+="<u>AUDIT_SERVER3</u>,"
fi

#output result and make action
echo ${ACTIVE_DB::-1} >> $LOG
if [ ! -z "$ABNORMAL_DB" ]; then
        echo -e "**ABNORMAL DATABASE: ${ABNORMAL_DB::-1}" | /usr/bin/mutt -s "ERROR: Database Services Abnormal" -- <u>db_adm</u>
fi

</pre>