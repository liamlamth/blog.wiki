<pre>
if [ $# -ne 1 ];then
	echo "Usage: $(basename $0) &lt;SID>"
	exit
fi

export ORACLE_SID=${1};
export oracle_sid=${1,,}

(
date "+%Y-%m-%d %H:%M:%S"

#### check if Oracle is running
if [ $(ps -fu oracle | grep -c "pmon_${ORACLE_SID}" | grep -vc grep) -gt 0 ] ; then
	export ORAENV_ASK=NO;
	echo "-->${ORACLE_SID} is running"

	alertLog=/u01/app/oracle/diag/rdbms/${oracle_sid}/${ORACLE_SID}/trace/alert_${ORACLE_SID}.log;
	
	###check if the alert log contains ORA- errors
	if [ $(grep -a ORA- ${alertLog} | grep -acv "ORA-0$\|ORA-30$\|ORA-31$\|ORA-235 \|ORA-609$\|ORA-01013\|ORA-3136") = 0 ] ; then
		echo "-->${ORACLE_SID} alert log ok"
	else
		grep -a ORA- ${alertLog} | grep -av "ORA-0$\|ORA-30$\|ORA-31$\|ORA-235 \|ORA-609$\|ORA-01013\|ORA-3136" | mutt -s "*** ERROR: ${ORACLE_SID} alerts on $(date +%Y-%m-%d) ***" db_adm
		echo "-->${ORACLE_SID} has alert log error"
	fi

	###check if the alert log contains corruption error
	if [ $(grep -ci corrupt ${alertLog}) = 0 ] ; then
		echo "-->${ORACLE_SID} alert log ok"
	else
		grep -ai corrupt ${alertLog} | mutt -s "*** ERROR: ${ORACLE_SID} alerts (block corruption) on $(date +%Y-%m-%d) ***" db_adm
		echo "-->${ORACLE_SID} has alert log error"
	fi

	###check if the alert log contains deadlock error
	if [ $(grep -aci deadlock ${alertLog}) = 0 ] ; then
		echo "-->${ORACLE_SID} alert log ok"
	else
		grep -ai 'lock' ${alertLog} | mutt -s "*** ERROR: ${ORACLE_SID} alerts (deadlck) on $(date +%Y-%m-%d) ***" db_adm
		echo "-->${ORACLE_SID} has alert log error"
	fi
	
else
	echo '.'| mutt -s "*** ERROR: Oracle ${ORACLE_SID} is not running on $(date +%Y-%m-%d) ***"   db_adm
	echo "-->Oracle ${ORACLE_SID} not running"
fi

) >> /log/checkOracle_${ORACLE_SID}.log 2>&1

</pre>