
_**HOW TO TAKE LOGICAL BACKUP BY CREATING A PAR FILE:**_

_**TERMINAL 1:**__

pwd

/u02/expdp_bkp

[oracle@localhost expdp_bkp]$ ll
total 5036
-rw-r-----. 1 oracle oinstall  217088 Oct  2 23:20 emp_scott_prod.dmp
-rw-r--r--. 1 oracle oinstall    1487 Oct  2 23:27 export.log
-rw-r-----. 1 oracle oinstall 4194304 Oct  2 22:41 full_prod.dmp
-rw-r--r--. 1 oracle oinstall   11163 Oct  2 22:41 full_prod.log
-rw-r--r--. 1 oracle oinstall     866 Oct 11 12:50 import.log
-rw-r--r--. 1 oracle oinstall    1560 Oct 11 12:28 scott.log
-rw-r-----. 1 oracle oinstall  442368 Oct  2 23:24 scott_prod.dmp
-rwxrwxr-x. 1 oracle oinstall      79 Oct 11 13:06 scott_prod.par
-rw-r-----. 1 oracle oinstall  270336 Oct  2 23:27 users_prod.dmp

[oracle@localhost expdp_bkp]$ rm scott_prod.par

[oracle@localhost expdp_bkp]$ vi scott_prod1.par


directory=sha
dumpfile=scott_prod1.dmp
logfile=scott_prod1.log
job_name=scott1
~
~
:WQ! ENTER

[oracle@localhost expdp_bkp]$ chmod 775 scott_prod1.par
[oracle@localhost expdp_bkp]$ ll
total 5044
-rw-r-----. 1 oracle oinstall  217088 Oct  2 23:20 emp_scott_prod.dmp
-rw-r--r--. 1 oracle oinstall    1487 Oct  2 23:27 export.log
-rw-r-----. 1 oracle oinstall 4194304 Oct  2 22:41 full_prod.dmp
-rw-r--r--. 1 oracle oinstall   11163 Oct  2 22:41 full_prod.log
-rw-r--r--. 1 oracle oinstall     866 Oct 11 12:50 import.log
-rw-r--r--. 1 oracle oinstall    1560 Oct 11 12:28 scott.log
-rwxrwxr-x. 1 oracle oinstall      79 Oct 11 13:17 scott_prod1.par
-rw-r-----. 1 oracle oinstall  442368 Oct  2 23:24 scott_prod.dmp
-rw-r--r--. 1 oracle oinstall     435 Oct 11 13:10 scott_prod.log
-rw-r-----. 1 oracle oinstall  270336 Oct  2 23:27 users_prod.dmp


_**TERMINAL 2:**_

SQL> !expdp system/oracle parfile=/u02/expdp_bkp/scott_prod1.par

Export: Release 19.0.0.0.0 - Production on Sat Oct 11 13:18:50 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SCOTT1":  system/******** parfile=/u02/expdp_bkp/scott_prod1.par
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
Processing object type SCHEMA_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/COMMENT
Processing object type SCHEMA_EXPORT/TABLE/INDEX/INDEX
Master table "SYSTEM"."SCOTT1" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SCOTT1 is:
  /u02/expdp_bkp/scott_prod1.dmp
Job "SYSTEM"."SCOTT1" successfully completed at Sat Oct 11 13:19:17 2025 elapsed 0 00:00:26









