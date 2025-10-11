
_**HOW TO RESTORE BACKUP BY IMPDP OF ANY DROPPED OR MISSING SCHEMA**_

SCHEMA NAME: SCOTT

_**TERMINAL 1:**_

login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sat Oct 11 12:11:25 2025
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Oct 11 12:13:26 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size                  8896832 bytes
Variable Size             989855744 bytes
Database Buffers          520093696 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> select name,open_mode from v$database;

NAME      OPEN_MODE
--------- --------------------
PROD      READ WRITE

SQL> conn scott/oracle
Connected.
SQL> show user
USER is "SCOTT"
SQL> select * from tab;

TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
DEPT
TABLE

EMP
TABLE

BONUS
TABLE


TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
SALGRADE
TABLE


SQL> col tname for a20
SQL> col tabtype for a20
SQL> /

TNAME                TABTYPE               CLUSTERID
-------------------- -------------------- ----------
DEPT                 TABLE
EMP                  TABLE
BONUS                TABLE
SALGRADE             TABLE

SQL> conn / as sysdba
Connected.
SQL> show user
USER is "SYS"
SQL> drop user scott cascade;

User dropped.

SQL> conn scott/oracle
ERROR:
ORA-01017: invalid username/password; logon denied


Warning: You are no longer connected to ORACLE.
SQL> conn / as sysdba
Connected.
SQL> desc dba_directories
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 OWNER                                     NOT NULL VARCHAR2(128)
 DIRECTORY_NAME                            NOT NULL VARCHAR2(128)
 DIRECTORY_PATH                                     VARCHAR2(4000)
 ORIGIN_CON_ID                                      NUMBER

SQL> col owner for a20
SQL> col DIRECTORY_NAME for a30
SQL> col DIRECTORY_PATH for a60
SQL> select owner,DIRECTORY_NAME,DIRECTORY_PATH from dba_directories;

OWNER                DIRECTORY_NAME
-------------------- ------------------------------
DIRECTORY_PATH
------------------------------------------------------------
SYS                  SHA
/u02/expdp_bkp

SYS                  SDO_DIR_WORK


SYS                  SDO_DIR_ADMIN
/u01/app/oracle/product/19.0.0/dbhome_1/md/admin


OWNER                DIRECTORY_NAME
-------------------- ------------------------------
DIRECTORY_PATH
------------------------------------------------------------
SYS                  XMLDIR
/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/xml

SYS                  XSDDIR
/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/xml/schema

SYS                  OPATCH_INST_DIR
/u01/app/oracle/product/19.0.0/dbhome_1/OPatch


OWNER                DIRECTORY_NAME
-------------------- ------------------------------
DIRECTORY_PATH
------------------------------------------------------------
SYS                  ORACLE_OCM_CONFIG_DIR2
/u01/app/oracle/product/19.0.0/dbhome_1/ccr/state

SYS                  ORACLE_BASE
/u01/app/oracle

SYS                  ORACLE_HOME
/u01/app/oracle/product/19.0.0/dbhome_1


OWNER                DIRECTORY_NAME
-------------------- ------------------------------
DIRECTORY_PATH
------------------------------------------------------------
SYS                  ORACLE_OCM_CONFIG_DIR
/u01/app/oracle/product/19.0.0/dbhome_1/ccr/state

SYS                  DATA_PUMP_DIR
/u01/app/oracle/admin/prod/dpdump/

SYS                  OPATCH_SCRIPT_DIR
/u01/app/oracle/product/19.0.0/dbhome_1/QOpatch


OWNER                DIRECTORY_NAME
-------------------- ------------------------------
DIRECTORY_PATH
------------------------------------------------------------
SYS                  OPATCH_LOG_DIR
/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/log

SYS                  JAVA$JOX$CUJS$DIRECTORY$
/u01/app/oracle/product/19.0.0/dbhome_1/javavm/admin/


14 rows selected.

SQL> set line 200 pages 200
SQL> /

OWNER                DIRECTORY_NAME                 DIRECTORY_PATH
-------------------- ------------------------------ ------------------------------               ------------------------------
SYS                  SHA                            /u02/expdp_bkp
SYS                  SDO_DIR_WORK
SYS                  SDO_DIR_ADMIN                  /u01/app/oracle/product/19.0.0               /dbhome_1/md/admin
SYS                  XMLDIR                         /u01/app/oracle/product/19.0.0               /dbhome_1/rdbms/xml
SYS                  XSDDIR                         /u01/app/oracle/product/19.0.0               /dbhome_1/rdbms/xml/schema
SYS                  OPATCH_INST_DIR                /u01/app/oracle/product/19.0.0               /dbhome_1/OPatch
SYS                  ORACLE_OCM_CONFIG_DIR2         /u01/app/oracle/product/19.0.0               /dbhome_1/ccr/state
SYS                  ORACLE_BASE                    /u01/app/oracle
SYS                  ORACLE_HOME                    /u01/app/oracle/product/19.0.0               /dbhome_1
SYS                  ORACLE_OCM_CONFIG_DIR          /u01/app/oracle/product/19.0.0               /dbhome_1/ccr/state
SYS                  DATA_PUMP_DIR                  /u01/app/oracle/admin/prod/dpd               ump/
SYS                  OPATCH_SCRIPT_DIR              /u01/app/oracle/product/19.0.0               /dbhome_1/QOpatch
SYS                  OPATCH_LOG_DIR                 /u01/app/oracle/product/19.0.0               /dbhome_1/rdbms/log
SYS                  JAVA$JOX$CUJS$DIRECTORY$       /u01/app/oracle/product/19.0.0               /dbhome_1/javavm/admin/

14 rows selected.

SQL> col  DIRECTORY_PATH for a80
SQL> /

OWNER                DIRECTORY_NAME                 DIRECTORY_PATH
-------------------- ------------------------------ --------------------------------------------------------------------------------
SYS                  SHA                            /u02/expdp_bkp
SYS                  SDO_DIR_WORK
SYS                  SDO_DIR_ADMIN                  /u01/app/oracle/product/19.0.0/dbhome_1/md/admin
SYS                  XMLDIR                         /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/xml
SYS                  XSDDIR                         /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/xml/schema
SYS                  OPATCH_INST_DIR                /u01/app/oracle/product/19.0.0/dbhome_1/OPatch
SYS                  ORACLE_OCM_CONFIG_DIR2         /u01/app/oracle/product/19.0.0/dbhome_1/ccr/state
SYS                  ORACLE_BASE                    /u01/app/oracle
SYS                  ORACLE_HOME                    /u01/app/oracle/product/19.0.0/dbhome_1
SYS                  ORACLE_OCM_CONFIG_DIR          /u01/app/oracle/product/19.0.0/dbhome_1/ccr/state
SYS                  DATA_PUMP_DIR                  /u01/app/oracle/admin/prod/dpdump/
SYS                  OPATCH_SCRIPT_DIR              /u01/app/oracle/product/19.0.0/dbhome_1/QOpatch
SYS                  OPATCH_LOG_DIR                 /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/log
SYS                  JAVA$JOX$CUJS$DIRECTORY$       /u01/app/oracle/product/19.0.0/dbhome_1/javavm/admin/

14 rows selected.

SQL> col DIRECTORY_PATH for a100
SQL> /

OWNER                DIRECTORY_NAME                 DIRECTORY_PATH
-------------------- ------------------------------ ------------------------------------------------------------------------------------------
SYS                  SHA                            /u02/expdp_bkp
SYS                  SDO_DIR_WORK
SYS                  SDO_DIR_ADMIN                  /u01/app/oracle/product/19.0.0/dbhome_1/md/ad
SYS                  XMLDIR                         /u01/app/oracle/product/19.0.0/dbhome_1/rdbms
SYS                  XSDDIR                         /u01/app/oracle/product/19.0.0/dbhome_1/rdbmsa
SYS                  OPATCH_INST_DIR                /u01/app/oracle/product/19.0.0/dbhome_1/OPatc
SYS                  ORACLE_OCM_CONFIG_DIR2         /u01/app/oracle/product/19.0.0/dbhome_1/ccr/s
SYS                  ORACLE_BASE                    /u01/app/oracle
SYS                  ORACLE_HOME                    /u01/app/oracle/product/19.0.0/dbhome_1
SYS                  ORACLE_OCM_CONFIG_DIR          /u01/app/oracle/product/19.0.0/dbhome_1/ccr/s
SYS                  DATA_PUMP_DIR                  /u01/app/oracle/admin/prod/dpdump/
SYS                  OPATCH_SCRIPT_DIR              /u01/app/oracle/product/19.0.0/dbhome_1/QOpat
SYS                  OPATCH_LOG_DIR                 /u01/app/oracle/product/19.0.0/dbhome_1/rdbms
SYS                  JAVA$JOX$CUJS$DIRECTORY$       /u01/app/oracle/product/19.0.0/dbhome_1/javav

14 rows selected.

SQL> col DIRECTORY_PATH for a110
SQL> /

OWNER                DIRECTORY_NAME                 DIRECTORY_PATH
-------------------- ------------------------------ ----------------------------------------------------------------------------------------------------
SYS                  SHA                            /u02/expdp_bkp
SYS                  SDO_DIR_WORK
SYS                  SDO_DIR_ADMIN                  /u01/app/oracle/product/19.0.0/dbhome_1/md/ad
SYS                  XMLDIR                         /u01/app/oracle/product/19.0.0/dbhome_1/rdbms
SYS                  XSDDIR                         /u01/app/oracle/product/19.0.0/dbhome_1/rdbmsa
SYS                  OPATCH_INST_DIR                /u01/app/oracle/product/19.0.0/dbhome_1/OPatc
SYS                  ORACLE_OCM_CONFIG_DIR2         /u01/app/oracle/product/19.0.0/dbhome_1/ccr/s
SYS                  ORACLE_BASE                    /u01/app/oracle
SYS                  ORACLE_HOME                    /u01/app/oracle/product/19.0.0/dbhome_1
SYS                  ORACLE_OCM_CONFIG_DIR          /u01/app/oracle/product/19.0.0/dbhome_1/ccr/s
SYS                  DATA_PUMP_DIR                  /u01/app/oracle/admin/prod/dpdump/
SYS                  OPATCH_SCRIPT_DIR              /u01/app/oracle/product/19.0.0/dbhome_1/QOpat
SYS                  OPATCH_LOG_DIR                 /u01/app/oracle/product/19.0.0/dbhome_1/rdbms
SYS                  JAVA$JOX$CUJS$DIRECTORY$       /u01/app/oracle/product/19.0.0/dbhome_1/javav

14 rows selected.

SQL> create or repalce directory sha as '/u02/expdp_bkp/';
create or repalce directory sha as '/u02/expdp_bkp/'
          *
ERROR at line 1:
ORA-00905: missing keyword


SQL> create or replace directory sha as '/u02/expdp_bkp/';

Directory created.

SQL> !impdp system/oracle directory=sha dumpfile=scott_prod.dmp logfile=scott.log

Import: Release 19.0.0.0.0 - Production on Sat Oct 11 12:27:57 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "SYSTEM"."SYS_IMPORT_FULL_01" successfully loaded/unloaded
Starting "SYSTEM"."SYS_IMPORT_FULL_01":  system/******** directory=sha dumpfile=scott_prod.dmp logfile=scott.log
Processing object type SCHEMA_EXPORT/USER
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/ROLE_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
. . imported "SCOTT"."EMP"                               8.773 KB      14 rows
. . imported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . imported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . imported "SCOTT"."BONUS"                                 0 KB       0 rows
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type SCHEMA_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "SYSTEM"."SYS_IMPORT_FULL_01" successfully completed at Sat Oct 11 12:28:14 2025 elapsed 0 00:00:15


SQL> show user
USER is "SYS"
SQL> conn scott/oracle
Connected.
SQL> show user
USER is "SCOTT"


_**TERMIANL 2:**_

login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sat Oct 11 12:13:10 2025 from anirbanbasak.lan
[oracle@localhost ~]$ cd /u02
[oracle@localhost u02]$ ll
total 4
drwxrwxr-x. 2 oracle oinstall 4096 Oct  2 23:26 expdp_bkp
[oracle@localhost u02]$ cd expdp_bkp
[oracle@localhost expdp_bkp]$ ll
total 5024
-rw-r-----. 1 oracle oinstall  217088 Oct  2 23:20 emp_scott_prod.dmp
-rw-r--r--. 1 oracle oinstall    1487 Oct  2 23:27 export.log
-rw-r-----. 1 oracle oinstall 4194304 Oct  2 22:41 full_prod.dmp
-rw-r--r--. 1 oracle oinstall   11163 Oct  2 22:41 full_prod.log
-rw-r-----. 1 oracle oinstall  442368 Oct  2 23:24 scott_prod.dmp
-rw-r-----. 1 oracle oinstall  270336 Oct  2 23:27 users_prod.dmp
[oracle@localhost expdp_bkp]$ pwd
/u02/expdp_bkp
[oracle@localhost expdp_bkp]$ ls -lt
total 5028
-rw-r--r--. 1 oracle oinstall    1560 Oct 11 12:28 scott.log
-rw-r--r--. 1 oracle oinstall    1487 Oct  2 23:27 export.log
-rw-r-----. 1 oracle oinstall  270336 Oct  2 23:27 users_prod.dmp
-rw-r-----. 1 oracle oinstall  442368 Oct  2 23:24 scott_prod.dmp
-rw-r-----. 1 oracle oinstall  217088 Oct  2 23:20 emp_scott_prod.dmp
-rw-r-----. 1 oracle oinstall 4194304 Oct  2 22:41 full_prod.dmp
-rw-r--r--. 1 oracle oinstall   11163 Oct  2 22:41 full_prod.log
[oracle@localhost expdp_bkp]$





