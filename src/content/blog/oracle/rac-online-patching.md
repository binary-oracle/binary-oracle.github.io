---
title: "Online Patching of Oracle RAC 19c"
description: "Online hot patching of Oracle RAC 19c using OPatch without restarting database instances, demonstrated with interim patch 39057637."
pubDate: 2026-12-15
tags:
  - Oracle Database
  - Oracle RAC
  - Oracle 19c
  - OPatch
  - Fleet Patching and Provisioning
  - Online Patching
  - Hot Patching
  - Patching
---

Oracle Real Application Clusters (RAC) provides database availability across multiple instances. Although rolling patching allows maintenance while other instances continue serving workloads, the instance being patched normally requires a restart.

For eligible database fixes, Oracle provides another maintenance method called **online patching**, also known as **hot patching**. This method allows a fix to be installed in the existing Database Home while the database instances continue running.

Although this article focuses on Oracle RAC 19c, online patching is also applicable to single-instance Oracle databases, provided that the patch explicitly supports online installation.

## What Is Online Patching?

Online patching allows supported database fixes to be introduced without restarting database instances. Unlike out-of-place maintenance, it operates on the existing Database Home.

Oracle identifies online hot patching with Fleet Patching and Provisioning (FPP) as a maintenance option for clustered database environments. OPatch is the underlying patching utility used for supported online patching scenarios.

See [Apply Software Updates — Oracle Database 19c][1] and [Patching and Upgrade Guidance and Recommendations][2].

## Online Patching vs. RAC Rolling Patching

| Characteristic | RAC Rolling Patching | Online Hot Patching |
| --- | --- | --- |
| Database Home | Existing or new home | Existing home |
| Instance restart | Normally required | Not required |
| Database availability | Other instances continue serving workloads | Instances remain running |
| Existing connections | May require draining or reconnection | No planned interruption |
| Applicability | Rolling-certified patches | Explicitly online-certified patches |

A patch that supports RAC rolling installation does not automatically support online installation.

## Which Patches Can Be Applied Online?

There is no universal list of bug categories that guarantees online applicability. Certification must be established for the particular patch, platform, database release, and installation method.

## Practical Example: Oracle RAC Online Hot Patching

### Patch 39057637: AIM:ORA-700 [KCBBHASHINSTALL_1] - KCBBHASHINSTALL

For this demonstration, we use Oracle interim patch **39057637**, which is delivered as a combo patch supporting both offline and online installation.

| Parameter | Value |
| --- | --- |
| Patch ID | 39057637 |
| Database Release | 19.32.0.0.260721DBRU |
| Required RU Patch | 39472050 |
| Platform | Linux x86-64 |
| Patch Type | Combo Patch |
| RAC Rolling Installable | Yes |
| Online Patchable | Yes |
| Data Guard Standby-First | Yes |
| Post-Installation Steps | Not Applicable |

A combo patch contains both conventional and online implementations of the same fix.

### Lab Environment

| Parameter | Value |
| --- | --- |
| Database | Oracle Database 19c Enterprise Edition |
| Database Version | 19.32.0.0.0 |
| RAC Node 1 | rac1 |
| RAC Node 2 | rac2 |
| Instance 1 | prod1 |
| Instance 2 | prod2 |
| OPatch Version | 12.2.0.1.55 |
| Oracle Home | /u01/app/oracle/product/19.0.0/dbhome_1 |
| Patch Execution Date | 14 December 2026 |

### Prerequisites

Perform the prerequisite checks on both RAC nodes as the Oracle software owner.

- Verify that RU 39472050 is installed.
- Use the latest compatible OPatch version.
- Ensure `make`, `ar`, `ld` and `nm` are available in PATH.
- Verify and save the Oracle Inventory.
- Ensure all services running from the Database Home remain available.
- Confirm sufficient memory and recovery arrangements.

```bash
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export PATH=$ORACLE_HOME/OPatch:$ORACLE_HOME/bin:$PATH

[oracle@rac1 39057637]$ opatch version; opatch lspatches
OPatch Version: 12.2.0.1.55

OPatch succeeded.
39222882;OJVM RELEASE UPDATE: 19.32.0.0.260721 (39222882)
39526364;OCW RELEASE UPDATE 19.32.0.0.0 (39526364)
39472050;Database Release Update : 19.32.0.0.260721 (39472050)

OPatch succeeded.
```

### Verify Database Availability

Before applying the patch, record the database and service status.

```bash
[oracle@rac1 ~]$ srvctl status database -db prod
Instance prod1 is running on node rac1
Instance prod2 is running on node rac2
```

Record the instance startup times:

```sql
SET pages 400 lines 200
COL host_name FORM a20
SELECT inst_id,
       instance_name,
       host_name,
       status,
       database_status,
       TO_CHAR(startup_time, 'YYYY-MM-DD HH24:MI:SS') AS startup_time
FROM gv$instance
ORDER BY inst_id;

   INST_ID INSTANCE_NAME    HOST_NAME            STATUS       DATABASE_STATUS   STARTUP_TIME
---------- ---------------- -------------------- ------------ ----------------- -------------------
         1 prod1            rac1.raclab.test     OPEN         ACTIVE            2026-12-01 14:26:41
         2 prod2            rac2.raclab.test     OPEN         ACTIVE            2026-12-01 14:25:53

```

These results can be compared after patching to establish whether any database instance was restarted.

### Stage the Patch

```bash
[oracle@rac1 ~]$ cd /tmp/
[oracle@rac1 tmp]$ unzip -q p39057637_1932000DBRU_Linux-x86-64.zip
```

### Inspect Patch Metadata

Before applying the patch, use `opatch query` to inspect its metadata and determine its supported installation characteristics.

```bash
[oracle@rac1 tmp]$ cd 39057637/
[oracle@rac1 39057637]$ opatch query .
Oracle Interim Patch Installer version 12.2.0.1.55
Copyright (c) 2026, Oracle Corporation.  All rights reserved.


Oracle Home       : /u01/app/oracle/product/19.0.0/dbhome_1
Central Inventory : /u01/app/oraInventory
   from           : /u01/app/oracle/product/19.0.0/dbhome_1/oraInst.loc
OPatch version    : 12.2.0.1.55
OUI version       : 12.2.0.7.0
Log file location : /u01/app/oracle/product/19.0.0/dbhome_1/cfgtoollogs/opatch/opatch2026-12-14_23-44-07PM_1.log

--------------------------------------------------------------------------------
 Patch created on 29 Jun 2026, 15:31:09 hrs PST8PDT
 Patch description: "AIM ORA-700 [KCBBHASHINSTALL_1] - KCBBHASHINSTALL"

 Need to shutdown Oracle instances: true
 Patch is roll-backable: true
 Patch is a "Patchset Update": false
 Patch is a rolling patch: true
 Patch is a FMW rolling patch: false
 Patch is a FMW feature bearing patch: false
 Patch is a Data Pump patch: false
 Patch is a sql patch: false
 Patch has sql related actions: false
 Patch is an online patch: false
 Patch is a portal patch: false
 Patch is an "auto-enabled" patch: false
 Patch is translatable: false

 List of platforms supported:
   226: Linux x86-64

 List of prereq patches: 
   39472050 

 List of overlay patches: 
   39472050 


 List of bugs to be fixed:
   39057637: AIM ORA-700 [KCBBHASHINSTALL_1] - KCBBHASHINSTALL

 This patch is a "singleton" patch.

 This patch belongs to the "db" product family 

 This patch supports the patching model as "one-off"

 This patch supports the language "en"

 List of executables affected:
   ORACLE_HOME/bin/oracle

 List of optional components:
   oracle.rdbms:  19.0.0.0.0

 List of optional actions:
   Update /u01/app/oracle/product/19.0.0/dbhome_1/lib/libserver19.a with /kcl.o
   cd /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/lib
     ; make -f ins_rdbms.mk ioracle ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1

  Possible XML representation of the patch:
<ONEOFF REF_ID="39057637" ROLLBACK="T" XML_INV_LOC="oneoffs/39057637/" ACT_INST_VER="12.2.0.7.0" INSTALL_TIME="2026.Dec.14 23:44:07 CET">
   <DESC></DESC>
   <REF_LIST>
      <REF NAME="oracle.rdbms" VER="19.0.0.0.0" HOME_IDX="0"/>
   </REF_LIST>
   <BUG_LIST>
     <BUG>39057637</BUG>
   </BUG_LIST>
   <FILE_LIST/>
</ONEOFF>

--------------------------------------------------------------------------------
--------------------------------------------------------------------------------
 Patch created on 29 Jun 2026, 15:31:10 hrs PST8PDT
 Patch description: "AIM ORA-700 [KCBBHASHINSTALL_1] - KCBBHASHINSTALL"

 Need to shutdown Oracle instances: false
 Patch is roll-backable: true
 Patch is a "Patchset Update": false
 Patch is a rolling patch: true
 Patch is a FMW rolling patch: false
 Patch is a FMW feature bearing patch: false
 Patch is a Data Pump patch: false
 Patch is a sql patch: false
 Patch has sql related actions: false
 Patch is an online patch: true
 Patch is a portal patch: false
 Patch is an "auto-enabled" patch: false
 Patch is translatable: false

 List of platforms supported:
   226: Linux x86-64

 List of prereq patches: 
   39472050 

 List of overlay patches: 
   39472050 


 List of bugs to be fixed:
   39057637: AIM ORA-700 [KCBBHASHINSTALL_1] - KCBBHASHINSTALL

 This patch is a "singleton" patch.

 This patch belongs to the "db" product family 

 This patch supports the patching model as "one-off"

 This patch supports the language "en"

 List of executables affected:
   ORACLE_HOME/bin/oracle

 List of optional components:
   oracle.rdbms:  19.0.0.0.0

 List of optional actions:
   Patch the Database instances with Online Patch hpatch/bug39057637.pch

  Possible XML representation of the patch:
<ONEOFF REF_ID="39057637" ROLLBACK="T" XML_INV_LOC="oneoffs/39057637/" ACT_INST_VER="12.2.0.7.0" INSTALL_TIME="2026.Dec.14 23:44:07 CET">
   <DESC></DESC>
   <REF_LIST>
      <REF NAME="oracle.rdbms" VER="19.0.0.0.0" HOME_IDX="0"/>
   </REF_LIST>
   <BUG_LIST>
     <BUG>39057637</BUG>
   </BUG_LIST>
   <FILE_LIST/>
</ONEOFF>

--------------------------------------------------------------------------------

OPatch succeeded.
```

The command returns two patch metadata entries because patch 39057637 is a combo patch containing both offline and online implementations.

| Characteristic | Offline Implementation | Online Implementation |
| --- | --- | --- |
| Instance shutdown required | true | false |
| Online patch | false | true |
| RAC rolling patch | true | true |
| Rollback supported | true | true |
| SQL patch | false | false |
| SQL-related actions | false | false |
| Required RU | 39472050 | 39472050 |
| Installation mechanism | Binary relinking | Online patch activation |

The offline implementation updates the `libserver19.a` archive with the patched `kcl.o` object file and relinks the Oracle executable using `ins_rdbms.mk`.

The online implementation uses the hot patch file `bug39057637.pch`, which is installed and enabled in the running database instances without requiring an instance restart.

Both implementations address the same bug and require the same base RU.

The `List of overlay patches` entry indicates that this interim patch overlays the specified Release Update.

The metadata also confirms that neither implementation contains SQL-related patch actions.

The `opatch query` command only inspects the patch metadata. It does not install or activate the patch.

### Check Patch Conflicts

Run the prerequisite conflict check against the target Oracle Home.

```bash
[oracle@rac1 39057637]$ opatch prereq CheckConflictAgainstOHWithDetail -ph .
Oracle Interim Patch Installer version 12.2.0.1.55
Copyright (c) 2026, Oracle Corporation.  All rights reserved.

PREREQ session

Oracle Home       : /u01/app/oracle/product/19.0.0/dbhome_1
Central Inventory : /u01/app/oraInventory
   from           : /u01/app/oracle/product/19.0.0/dbhome_1/oraInst.loc
OPatch version    : 12.2.0.1.55
OUI version       : 12.2.0.7.0
Log file location : /u01/app/oracle/product/19.0.0/dbhome_1/cfgtoollogs/opatch/opatch2026-12-14_23-44-45PM_1.log

Invoking prereq "checkconflictagainstohwithdetail"

Prereq "checkConflictAgainstOHWithDetail" passed.

OPatch succeeded.
```

This confirms that the prerequisite conflict check passed for the Oracle Home on `rac1`.

Perform the same prerequisite checks on the remaining RAC nodes.

OPatch automatically rolls back existing subset patches when applicable. If unresolved conflicts are reported, stop and contact Oracle Support.

### Online Patch Report Mode

Before applying the patch, use the `-report` option to review the intended online patching operation.

Execute the command from the first RAC node:

```bash
[oracle@rac1 39057637]$ $ORACLE_HOME/OPatch/opatch apply -online -report -silent -connectString prod1:sys::**********::rac1,prod2:sys::**********::rac2
Oracle Interim Patch Installer version 12.2.0.1.55
Copyright (c) 2026, Oracle Corporation.  All rights reserved.


Oracle Home       : /u01/app/oracle/product/19.0.0/dbhome_1
Central Inventory : /u01/app/oraInventory
   from           : /u01/app/oracle/product/19.0.0/dbhome_1/oraInst.loc
OPatch version    : 12.2.0.1.55
OUI version       : 12.2.0.7.0
Log file location : /u01/app/oracle/product/19.0.0/dbhome_1/cfgtoollogs/opatch/opatch2026-12-14_23-49-13PM_1.log

Verifying environment and performing prerequisite checks...
DB instances are up and running
Instance:prod1 is running on node:rac1
Instance:prod2 is running on node:rac2
OPatch Apply Session is Online.

The following online patch(es) will be applied: 
39057637 

OPatch continues with these patches:   39057637  

Do you want to proceed? [y|n]
Y (auto-answered by -silent)
User Responded with: Y
All checks passed.
Backing up files...
Applying interim patch '39057637' to OH '/u01/app/oracle/product/19.0.0/dbhome_1'
Users request no RAC file generation.  Do not create MP files.

Skip patching component oracle.rdbms, 19.0.0.0.0 and its actions.
The actions are reported here, but are not performed.

Skip invocation of SQL commands...
ApplySession skipping inventory update.
Users request no RAC file generation.  Do not create MP files.

Patching in all-node mode.

Updating nodes 'rac2' 
   Apply-related files are:
     FP = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-49-13PM/rac/copy_files.txt"
     DP = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-49-13PM/rac/copy_dirs.txt"
     FR = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-49-13PM/rac/remove_files.txt"
     DR = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-49-13PM/rac/remove_dirs.txt"
     MP = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-49-13PM/rac/make_cmds.txt"
     RC = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-49-13PM/rac/remote_cmds.txt"

FR file not exist.  There are no files to be removed on remote nodes.
DR file not exist.  There are no dirs. to be removed on remote nodes.
FP file not exist.  There are no files to be propagated to the remote nodes.
DP file not exist.  There are no dirs. to be propagated to the remote nodes.
MP file not exist.  There are no commands to be invoked on the remote nodes.
RC file not exist.  There are no commands to be run on the remote nodes.
Installing and enabling the online patch 'bug39057637.pch', on database 'prod2' on node 'rac2'.

Patch 39057637 successfully applied.
Log file location: /u01/app/oracle/product/19.0.0/dbhome_1/cfgtoollogs/opatch/opatch2026-12-14_23-49-13PM_1.log

OPatch succeeded.
```

The report-mode session confirms that:

- Both RAC instances are running.
- OPatch recognizes the operation as an online patching session.
- Patch 39057637 is selected for online installation.
- The system modification phase has not started.


### Apply the Online Patch

After reviewing the prerequisite checks and report-mode output, apply the online patch from `rac1`.

```bash
$ORACLE_HOME/OPatch/opatch apply -online -silent \
-connectString 'prod1:sys:<PASSWORD>:rac1,prod2:sys:<PASSWORD>:rac2'
```

The `-connectString` parameter identifies each RAC instance using the following format:

```text
<SID>:<USERNAME>:<PASSWORD>:<NODE_NAME>
```

Multiple instances are separated by commas.

Output:

```text
[oracle@rac1 39057637]$ $ORACLE_HOME/OPatch/opatch apply -online -silent -connectString prod1:sys:**********:rac1,prod2:sys::**********::rac2
Oracle Interim Patch Installer version 12.2.0.1.55
Copyright (c) 2026, Oracle Corporation.  All rights reserved.


Oracle Home       : /u01/app/oracle/product/19.0.0/dbhome_1
Central Inventory : /u01/app/oraInventory
   from           : /u01/app/oracle/product/19.0.0/dbhome_1/oraInst.loc
OPatch version    : 12.2.0.1.55
OUI version       : 12.2.0.7.0
Log file location : /u01/app/oracle/product/19.0.0/dbhome_1/cfgtoollogs/opatch/opatch2026-12-14_23-50-16PM_1.log

Verifying environment and performing prerequisite checks...
DB instances are up and running
Instance:prod1 is running on node:rac1
Instance:prod2 is running on node:rac2
OPatch Apply Session is Online.

The following online patch(es) will be applied: 
39057637 

OPatch continues with these patches:   39057637  

Do you want to proceed? [y|n]
Y (auto-answered by -silent)
User Responded with: Y
All checks passed.
Backing up files...
Applying interim patch '39057637' to OH '/u01/app/oracle/product/19.0.0/dbhome_1'

Patching component oracle.rdbms, 19.0.0.0.0...
Installing and enabling the online patch 'bug39057637.pch', on database 'prod1'.

this command is not applicable for the remote node rac2, so no op.

Patching in all-node mode.

Updating nodes 'rac2' 
   Apply-related files are:
     FP = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/copy_files.txt"
     DP = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/copy_dirs.txt"
     FR = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/remove_files.txt"
     DR = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/remove_dirs.txt"
     MP = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/make_cmds.txt"
     RC = "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/remote_cmds.txt"

No directories to be removed on remote nodes...
Instantiating the file "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/copy_files.txt.instantiated" by replacing $ORACLE_HOME in "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/copy_files.txt" with actual path.
Propagating files to remote nodes...
Instantiating the file "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/copy_dirs.txt.instantiated" by replacing $ORACLE_HOME in "/u01/app/oracle/product/19.0.0/dbhome_1/.patch_storage/NApply/2026-12-14_23-50-16PM/rac/copy_dirs.txt" with actual path.
Propagating directories to remote nodes...
Installing and enabling the online patch 'bug39057637.pch', on database 'prod2' on node 'rac2'.

Patch 39057637 successfully applied.
Log file location: /u01/app/oracle/product/19.0.0/dbhome_1/cfgtoollogs/opatch/opatch2026-12-14_23-50-16PM_1.log

OPatch succeeded.
```

OPatch performs the following operations:

1. Verifies that both RAC instances are running.
2. Selects the online implementation of patch 39057637.
3. Backs up the required files.
4. Installs and enables `bug39057637.pch` on instance `prod1`.
5. Propagates the required patch files and directories to `rac2`.
6. Installs and enables the online patch on instance `prod2`.
7. Reports successful patch installation.

The intermediate message:

```text
this command is not applicable for the remote node rac2, so no op.
```

does not indicate a failure. The subsequent all-node patching phase updates the remote node and explicitly reports successful installation and activation on `prod2`.

Unlike conventional RAC rolling patching, there is no need to manually stop the database instances or execute the installation command separately on each node for this documented online procedure.

### Verify Runtime Patch Activation

After installation, connect to the database instance as SYSDBA.

```bash
[oracle@rac1 ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Dec 14 23:36:32 2026
Version 19.32.0.0.0

Copyright (c) 1982, 2026, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.32.0.0.0

SQL> oradebug patch list

Patch File Name                                   State
================                                =========
bug39057637.pch                                  ENABLED
```

The `ENABLED` state confirms that the online patch is active in the connected database instance.

This is an important distinction between checking the Oracle Home inventory and checking runtime patch activation.

The Oracle Inventory confirms that a patch is registered in the Oracle Home, whereas `ORADEBUG PATCH LIST` confirms the state of the online patch in the running database instance.

For RAC, repeat the runtime verification on every patched instance.

### Verify Oracle Inventory

Check the installed patches:

```bash
[oracle@rac1 ~]$ opatch lspatches
39057637;AIM ORA-700 [KCBBHASHINSTALL_1] - KCBBHASHINSTALL;(online)
39222882;OJVM RELEASE UPDATE: 19.32.0.0.260721 (39222882)
39526364;OCW RELEASE UPDATE 19.32.0.0.0 (39526364)
39472050;Database Release Update : 19.32.0.0.260721 (39472050)

OPatch succeeded.
```

The `(online)` suffix confirms that patch 39057637 is registered as an online patch rather than a conventional offline interim patch.

The output also confirms that the required Database RU 39472050 remains installed.

| Verification Method | Purpose |
| --- | --- |
| `opatch query .` | Inspect patch metadata and supported installation modes |
| `opatch prereq CheckConflictAgainstOHWithDetail -ph .` | Check conflicts against the Oracle Home |
| `opatch apply -online -report` | Review the intended online patching operation |
| `opatch lspatches` | Verify patch registration in the Oracle Inventory |
| `ORADEBUG PATCH LIST` | Verify runtime online patch activation |
| `GV$INSTANCE` | Verify instance status and startup times |

### Verify Database Availability

Repeat the database and service checks:

```bash
[oracle@rac1 ~]$ srvctl status database -db prod
Instance prod1 is running on node rac1
Instance prod2 is running on node rac2
```

Compare the instance startup times with the pre-patching results:

```sql
SELECT inst_id,
       instance_name,
       host_name,
       status,
       database_status,
       TO_CHAR(startup_time, 'YYYY-MM-DD HH24:MI:SS') AS startup_time
FROM gv$instance
ORDER BY inst_id;
```

Unchanged startup times provide evidence that the instances were not restarted.

Perform the alert log check on each RAC instance and monitor the database under normal workload.

The patch metadata confirms that there are no SQL-related patch actions, and the README specifies no post-installation steps.

Therefore, Datapatch is not required specifically for this patch.

The OPatch execution output confirms successful installation and activation on both RAC instances. 

## Online Patch Rollback

If rollback is required, execute the following command from the first RAC node:

```bash
$ORACLE_HOME/OPatch/opatch rollback -id 39057637 \
-connectString 'prod1:sys:<PASSWORD>:rac1,prod2:sys:<PASSWORD>:rac2'
```

According to the README, OPatch automatically rolls back the online patch from the specified RAC instances sequentially.

Verify the Oracle Inventory:

```bash
opatch lspatches
opatch lsinventory
```

Verify the runtime patch state on both instances:

```sql
ORADEBUG PATCH LIST
```

The rollback procedure is based on the Oracle patch README and was not executed in this demonstration.

## Single-Instance Online Patching

The same combo patch also supports online installation on single-instance Oracle databases.

Installation:

```bash
opatch apply -online \
-connectString '<SID>:<USERNAME>:<PASSWORD>:'
```

Rollback:

```bash
opatch rollback -id 39057637 \
-connectString '<SID>:<USERNAME>:<PASSWORD>:'
```

Execute the installation command from the extracted patch directory.

## Conclusion

Online hot patching is a specialized maintenance option for Oracle RAC 19c that allows eligible database fixes to be installed without requiring database instance restarts.

In this demonstration, patch 39057637 was successfully installed across both RAC nodes using a single `opatch apply -online` command.

The patch was registered in the Oracle Inventory with the `(online)` suffix, and runtime activation was independently confirmed on the connected database instance using `ORADEBUG PATCH LIST`.

Online patching is particularly useful when an urgent fix is required and downtime cannot be scheduled. However, it does not replace routine Release Update maintenance.

Always review the patch-specific README, inspect the patch metadata, verify prerequisites, confirm runtime activation on every affected instance, and validate database and application availability.

## References

- [Oracle Database 19c — Apply Software Updates][1]
- [Oracle Database 19c — Patching and Upgrade Guidance and Recommendations][2]
- [Oracle Database Patch Maintenance][3]
- [Oracle High Availability Solutions for Planned Downtime][4]
- [My Oracle Support — RDBMS Online Patching Aka Hot Patching (KB140524)][5]
- [Oracle OPatch Syntax and Commands][6]
- [Oracle RAC Administration and Deployment Guide][7]
- [Rolling Patch — OPatch Support for RAC (KB139091)][8]
- [Latest Version of OPatch (KB151684)][9]
- Oracle Patch 39057637 README — Oracle Database 19.32.0.0.260721DBRU

[1]: https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/apply-software-update.html
[2]: https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/patching-and-upgrade-guidance-and-recommendations.html
[3]: https://docs.oracle.com/en/database/oracle/oracle-database/19/dbptc/
[4]: https://docs.oracle.com/en/database/oracle/oracle-database/12.2/haovw/ha-planned-downtime.html
[5]: https://support.oracle.com/support/?documentId=KB140524
[6]: https://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_commands.htm
[7]: https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/
[8]: https://support.oracle.com/support/?documentId=KB139091
[9]: https://support.oracle.com/support/?documentId=KB151684