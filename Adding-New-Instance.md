First let's add new entry to LDAP. I will use the CLI.

Login as root to logwatch and add an example entry.
#+begin_example
# cd /home/oi_ldap/
# ldapadd -x -D "cn=Manager,dc=orainf,dc=com" -W -f example2.ldif
Enter LDAP Password:
#+end_example

Now edit the LDAP entries and find your new one
#+begin_example
# ldapvi -D "cn=Manager,dc=orainf,dc=com" --host logwatch --discover
#+end_example

At the end we should see something like:
#+begin_example
29 cn=TEST,cn=OracleContext,dc=orainf,dc=com
objectClass: orclService
cn: TEST
orclOracleHome: /TEST/u01/app/oracle/product/10.2
orclNetDescString: (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=dbhost)(PORT=1521))(CONNECT_DATA=(SID=TEST)))
orclVersion: 10.2.0.4
orclSystemName: dbhost
orclSid: TEST
#+end_example

Now the way I usually do it is to replace the TEST with something more meaningful and add some new attributes if I need them. So at the end it looks like:
#+begin_example
28 cn=PROD2,cn=OracleContext,dc=orainf,dc=com
objectClass: orclService
orclOracleHome: /TEST/u01/app/oracle/product/10.2
cn: PROD2
orainfDbAlertLogFile: /u01/app/oracle/diag/rdbms/prod/prod2/trace/alert_prod2.log
orainfDbAlertLogMonitoring: TRUE
orainfDbMusasStart: 00:00
orainfDbMusasEnd: 23:00
orainfDbMusasMonitoring: TRUE
orainfDbMusasMonitoringMode: awr
orainfDbRrdoraIndexHash: MjQyNzcK
orainfDbRrdoraUser: apps
orainfOsLogwatchIndexHash: MjE0MzUK
orainfOsLogwatchUser: logwatch
orainfOsLogwatchUserAuth: password
orclNetDescString: (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=prd-02)(PORT=1521))(CONNECT_DATA=(SID=PROD2)))
orclSid: PROD2
orclSystemName: prd-02
orclVersion: 11.2.0.4
#+end_example


