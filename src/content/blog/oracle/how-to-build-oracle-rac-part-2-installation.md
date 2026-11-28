---
title: "Oracle RAC 19c from Scratch – Part 2: Grid Infrastructure, ASM, and RAC Database"
description: "Install Oracle Grid Infrastructure and Oracle Database 19c RU 19.32 on Oracle Linux 10.2, configure ASM storage, and create a two-node Oracle RAC database."
pubDate: 2026-11-14
tags:
  - Oracle RAC
  - Oracle Database 19c
  - Oracle Grid Infrastructure
  - Oracle Linux
  - Oracle ASM
  - Oracle Clusterware
---

Oracle RAC 19c from Scratch – Part 2 continues the two-node laboratory prepared in [Part 1: Infrastructure](./how-to-build-oracle-rac-part-1-infrastructure.md).

Part 1 covered Oracle VM VirtualBox 7.1, the dedicated BIND DNS server, Oracle Linux 10.2 installation, public and private networking, and preparation of five shared ASM candidate disks.

Those procedures will not be repeated here.

This article focuses on the Oracle-specific installation:

1. Download Oracle Grid Infrastructure and Database 19c software.
2. Prepare Oracle Linux 10.2 for Oracle 19c.
3. Configure persistent ASM disk permissions.
4. Configure SSH and validate cluster prerequisites.
5. Install Oracle Grid Infrastructure 19c RU 19.32.
6. Configure and verify ASM disk groups.
7. Install Oracle Database 19c RU 19.32.
8. Create the two-node RAC database using DBCA.
9. Validate the completed Oracle RAC environment.

> **Installation record (15 November 2026):** Sections 1–6 include the executed installation steps, existing terminal output, and screenshots. RAC1 completed its Grid Infrastructure root configuration, but the overall installer post-check failed because ASM was not running on RAC2. Section 7 onward remains planned and has not been completed.

> **Firewall note:** The public, private, and HAIP trusted-source rules are mandatory for this tested lab configuration. The captured installer run still shows an ASM integrity failure, do not misrepresent that run as a successful final validation.

> **Compatibility:** Oracle Database 19c support on Oracle Linux 10 starts with Release Update 19.32. This laboratory targets RU 19.32. The original Oracle 19.3 installation images must be patched during installation using the Oracle-supported procedure.

Official references:

- [Oracle Grid Infrastructure Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Supported Oracle Linux 10 Distributions](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/supported-oracle-linux-10-distributions-for-x86-64.html)
- [Installing Oracle Database 19c on Oracle Linux 10](https://docs.oracle.com/en/database/oracle/oracle-database/19/rnrdm/installing-oracle-database-19c-oracle-linux-10-and-red-hat-enterprise-linux-10.html)

---

# Phase 1: Software and Oracle Linux 10 Prerequisites

## 1. Laboratory Configuration

The environment consists of three Oracle Linux virtual machines.

| Virtual machine | Hostname | Role |
|---|---|---|
| DNS | `rac-dns.raclab.test` | Dedicated BIND DNS server |
| RAC1 | `rac1.raclab.test` | First Oracle RAC node |
| RAC2 | `rac2.raclab.test` | Second Oracle RAC node |

### 1.1 Network Configuration

| Network | RAC1 | RAC2 |
|---|---|---|
| Public | `192.168.56.101` | `192.168.56.102` |
| Private | `192.168.57.101` | `192.168.57.102` |
| VIP | `192.168.56.111` | `192.168.56.112` |

The DNS server uses:

```text
rac-dns.raclab.test
192.168.56.10
```

The SCAN hostname is:

```text
rac-scan.raclab.test
```

It resolves to:

```text
192.168.56.121
192.168.56.122
192.168.56.123
```

The RAC nodes have three network adapters.

| Interface | Purpose |
|---|---|
| `enp0s3` | VirtualBox NAT |
| `enp0s8` | Public network |
| `enp0s9` | Private interconnect |

The VIP and SCAN addresses are not configured manually on the Linux interfaces. Oracle Clusterware will manage these addresses.

### 1.2 Shared Storage

The five shared disks prepared in Part 1 are:

| Disk | Capacity | Planned ASM disk group |
|---|---:|---|
| `asm-ocr01.vdi` | 10 GiB | OCR |
| `asm-ocr02.vdi` | 10 GiB | OCR |
| `asm-ocr03.vdi` | 10 GiB | OCR |
| `asm-data01.vdi` | 100 GiB | DATA |
| `asm-fra01.vdi` | 50 GiB | FRA |

The disks have already been partitioned.

They must not be repartitioned or formatted with a conventional Linux filesystem.

The planned ASM redundancy is:

- `OCR`: NORMAL redundancy.
- `DATA`: EXTERNAL redundancy.
- `FRA`: EXTERNAL redundancy.

The three OCR disks will be configured as separate ASM failure groups.

Because all disks reside on one physical VirtualBox host, the configuration demonstrates ASM redundancy but does not provide production-grade physical fault isolation.

### 1.3 Infrastructure Prerequisites

The following configuration was covered in Part 1:

- Oracle Linux 10.2 installation.
- Public and private network configuration.
- DNS forward and reverse resolution.
- VIP and SCAN DNS records.
- Shared disk preparation.
- Hostname and network verification.

These procedures are not repeated in this article.

Before continuing, ensure that:

- Both RAC nodes are reachable.
- The private interconnect works.
- The system resolver resolves the RAC hostnames and SCAN correctly.
- Both nodes have synchronized clocks.
- All five shared disks are visible on both nodes.

In particular, unresolved DNS or Chrony problems from Part 1 must be corrected before Grid Infrastructure installation.

---

## 2. Download Oracle 19.32 Software and OPatch

This laboratory uses Oracle Grid Infrastructure and Oracle Database 19c at Release Update **19.32**.

The installation starts with the original Oracle 19c base images and applies the supported Release Update during installation.

### 2.1 Required Downloads

Download the following files:

| Software | Purpose |
|---|---|
| Oracle Grid Infrastructure 19c base image | Grid Infrastructure installation |
| Oracle Database 19c base image | Database software installation |
| Oracle 19.32 OJVM + GI RU combo | Release Update components |
| Latest compatible OPatch | Patch installation |
| Required one-off patches | Oracle Linux 10 compatibility, where applicable |

Download the Oracle base images from:

https://www.oracle.com/database/technologies/oracle-database-software-downloads.html

Download the patches from:

https://support.oracle.com

### 2.2 Oracle 19.32 Patch Selection

The intended patch combination is:

```text
COMBO OF OJVM RU COMPONENT 19.32
+ GI RU 19.32
```

The combination patch is identified in available patch metadata as:

```text
Patch 39618711
```

The associated component identifiers reported in patch metadata are:

| Component | Reported patch ID |
|---|---|
| OJVM + GI RU combination | `39618711` |
| GI RU 19.32 | `39467003` |
| Database RU 19.32 | `39472050` |
| OJVM RU 19.32 | `39803650` |

**Important:** Confirm these identifiers, their applicability to Linux x86-64, and the exact archive contents in My Oracle Support before installation.

The GI RU includes the Database RU payload used by Oracle's GI patching workflow.

The Database home still requires its own installation-time patching and subsequent inventory verification.

The OJVM component is separate from the GI RU. Its installation requirements must be taken from the OJVM patch README.

### 2.3 Download the Latest Compatible OPatch

Download:

```text
Patch 6880880
```

Select the OPatch download for:

```text
Oracle Database 19c
Linux x86-64
```

Oracle's Oracle Linux 10 installation guidance requires OPatch version:

```text
12.2.0.1.52 or later
```

Use the latest version compatible with the selected Oracle homes and the 19.32 patch README.

### 2.4 Review the Required One-Off Patches

Oracle's published Oracle Linux 10 instructions for RU 19.32 include additional one-off patches.

Those patch IDs must not automatically be reused for RU 19.32.

Before installing, review:

1. The 19.32 GI RU README.
2. The 19.32 Database RU README.
3. The Oracle Linux 10 installation instructions.
4. Current My Oracle Support certification and known-issues notes.

Record the exact one-off patches required for the selected installation.

### 2.5 Stage the Installation Files

**Server: RAC1 (software staging only)**

**Why RAC1 only?** RAC1 is the *installation launch node*. The Grid Infrastructure and Database base images are extracted into their respective local Oracle homes on RAC1, and the cluster-aware installers deploy the software to RAC2 over SSH. Keeping the downloaded ZIP files and patch archives on RAC1 avoids duplicating large downloads and patch staging on RAC2. The staging directories (`/u01/software` and `/u01/patches`) are **not shared storage** and do not need to exist on RAC2 for this installer-driven deployment. The installer homes, users, prerequisites, ASM disk access, and required directory permissions **must** be ready on both nodes. Follow the patch READMEs if a particular patching step requires files on additional nodes.

**Run on RAC1 only:**

```bash
[root@rac1 ~]# mkdir -p /u01/{software,patches}
[root@rac1 ~]# chown grid:oinstall /u01/{patches,software}
```

Copy the downloaded archives into the appropriate directories on RAC1. The later Grid Infrastructure and Database installer commands are launched from RAC1; **do not manually unzip the software into RAC2’s Oracle homes** when following this cluster-aware installation workflow.

---

## 3. Prepare Oracle Linux 10.2 for Oracle 19c

Oracle Linux 10 has different package and compatibility requirements from earlier Oracle Linux releases.

Do not reuse package lists from Oracle Linux 7, 8, or 9 without checking the Oracle Linux 10 installation documentation.

The following steps must be performed on both RAC nodes unless otherwise stated. The `grid` user will own Grid Infrastructure and ASM, the existing `oracle` user will own the Database installation.

### 3.1 Verify the Supported Kernel

Oracle documents the following minimum Oracle Linux 10 kernel versions for Oracle Database 19c starting with RU 19.32.

| Kernel | Minimum supported version |
|---|---|
| UEK 8 | `6.12.0-104.43.4.2.el10uek.x86_64` |
| RHCK | `6.12.0-55.40.1.0.1.el10_0.x86_64` |

Oracle recommends using the latest available Oracle Linux 10 release and an appropriate supported kernel.

The installed kernel was checked in Part 1. Confirm that it remains within the supported range before installing Oracle software.

Reference:

[Supported Oracle Linux 10 Distributions for x86-64](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/supported-oracle-linux-10-distributions-for-x86-64.html)

### 3.2 Install the Oracle Database Preinstallation RPM

**Run on both RAC1 and RAC2, as root.** The full terminal transcript below was captured on **RAC1 only**. On RAC2, run the same installation and verification commands, the package versions and output may differ.

Verify package availability:

```bash
[root@rac1 ~]# dnf info oracle-database-preinstall-19c
Last metadata expiration check: 0:01:49 ago on Sat 14 Nov 2026 05:38:53 PM CET.
Installed Packages
Name         : oracle-database-preinstall-19c
Version      : 1.0
Release      : 1.el10
Architecture : x86_64
Size         : 81 k
Source       : oracle-database-preinstall-19c-1.0-1.el10.src.rpm
Repository   : @System
From repo    : ol10_appstream
Summary      : Oracle Database Preinstallation RPM
License      : GPLv2
Description  : The Oracle Database Preinstallation RPM automatically installs any additional
             : packages needed for installing Oracle Grid Infrastructure and Oracle Database
             : and configures your server operating system automatically, including setting
             : kernel parameters and other basic operating system requirements for install.

Available Packages
Name         : oracle-database-preinstall-19c
Version      : 1.0
Release      : 1.el10
Architecture : src
Size         : 38 k
Source       : None
Repository   : ol10_appstream
Summary      : Oracle Database Preinstallation RPM
License      : GPLv2
Description  : The Oracle Database Preinstallation RPM automatically installs any additional
             : packages needed for installing Oracle Grid Infrastructure and Oracle Database
             : and configures your server operating system automatically, including setting
             : kernel parameters and other basic operating system requirements for install.
```

Install the package:

```bash
[root@rac1 ~]# dnf install -y oracle-database-preinstall-19c
Oracle Linux 10 BaseOS Latest (x86_64)                                                                                                                                                                       17 kB/s | 4.2 kB     00:00    
Oracle Linux 10 BaseOS Latest (x86_64)                                                                                                                                                                       47 MB/s |  86 MB     00:01    
Oracle Linux 10 Application Stream Packages (x86_64)                                                                                                                                                        105 kB/s | 4.2 kB     00:00    
Oracle Linux 10 Application Stream Packages (x86_64)                                                                                                                                                         25 MB/s | 6.2 MB     00:00    
Oracle Linux 10 UEK Release 8 (x86_64)                                                                                                                                                                       41 kB/s | 3.5 kB     00:00    
Oracle Linux 10 UEK Release 8 (x86_64)                                                                                                                                                                       47 MB/s |  45 MB     00:00    
Last metadata expiration check: 0:00:01 ago on Sat 14 Nov 2026 05:38:53 PM CET.
Dependencies resolved.
============================================================================================================================================================================================================================================
 Package                                                            Architecture                               Version                                                         Repository                                              Size
============================================================================================================================================================================================================================================
Installing:
 oracle-database-preinstall-19c                                     x86_64                                     1.0-1.el10                                                      ol10_appstream                                          35 k
Installing dependencies:
 avahi-libs                                                         x86_64                                     0.9~rc2-2.el10                                                  ol10_baseos_latest                                      98 k
 bc                                                                 x86_64                                     1.07.1-23.el10                                                  ol10_baseos_latest                                     136 k
 checkpolicy                                                        x86_64                                     3.10-1.el10                                                     ol10_appstream                                         410 k
 fontconfig                                                         x86_64                                     2.15.0-7.el10                                                   ol10_appstream                                         333 k
 freetype                                                           x86_64                                     2.13.2-8.el10                                                   ol10_baseos_latest                                     415 k
 graphite2                                                          x86_64                                     1.3.14-17.el10                                                  ol10_baseos_latest                                     101 k
 gssproxy                                                           x86_64                                     0.9.2-10.el10                                                   ol10_baseos_latest                                     126 k
 harfbuzz                                                           x86_64                                     8.4.0-6.el10                                                    ol10_baseos_latest                                     1.0 M
 initscripts                                                        x86_64                                     10.26-2.0.1.el10                                                ol10_baseos_latest                                     290 k
 ksh                                                                x86_64                                     3:1.0.10-9.0.1.el10                                             ol10_appstream                                         967 k
 libXi                                                              x86_64                                     1.8.1-7.el10_2.3                                                ol10_appstream                                          53 k
 libXrender                                                         x86_64                                     0.9.11-8.el10_2.1                                               ol10_appstream                                          35 k
 libXtst                                                            x86_64                                     1.2.4-8.el10_2.1                                                ol10_appstream                                          24 k
 libev                                                              x86_64                                     4.33-15.el10                                                    ol10_baseos_latest                                      64 k
 libnfsidmap                                                        x86_64                                     1:2.8.3-5.0.1.el10_2                                            ol10_baseos_latest                                     139 k
 libnsl                                                             x86_64                                     2.39-128.0.1.el10_2                                             ol10_baseos_latest                                     169 k
 libpng                                                             x86_64                                     2:1.6.40-11.el10_2.1                                            ol10_baseos_latest                                     138 k
 libtirpc                                                           x86_64                                     1.3.5-1.el10                                                    ol10_baseos_latest                                     102 k
 libverto-libev                                                     x86_64                                     0.3.2-10.el10                                                   ol10_baseos_latest                                      13 k
 libxcrypt-compat                                                   x86_64                                     4.4.36-10.el10                                                  ol10_appstream                                          90 k
 lm_sensors-libs                                                    x86_64                                     3.6.0-20.el10                                                   ol10_appstream                                          40 k
 net-tools                                                          x86_64                                     2.0-0.73.20160912git.el10                                       ol10_baseos_latest                                     341 k
 nfs-utils                                                          x86_64                                     1:2.8.3-5.0.1.el10_2                                            ol10_baseos_latest                                     615 k
 pcp-conf                                                           x86_64                                     7.0.3-5.0.2.el10_2                                              ol10_appstream                                          42 k
 pcp-libs                                                           x86_64                                     7.0.3-5.0.2.el10_2                                              ol10_appstream                                         805 k
 policycoreutils-python-utils                                       noarch                                     3.10-2.el10_2                                                   ol10_appstream                                         250 k
 python3-audit                                                      x86_64                                     4.0.3-5.0.1.el10                                                ol10_appstream                                          87 k
 python3-distro                                                     noarch                                     1.9.0-5.el10                                                    ol10_appstream                                          66 k
 python3-libsemanage                                                x86_64                                     3.10-1.el10                                                     ol10_appstream                                         140 k
 python3-policycoreutils                                            noarch                                     3.10-2.el10_2                                                   ol10_appstream                                         2.6 M
 python3-setools                                                    x86_64                                     4.6.0-3.el10                                                    ol10_baseos_latest                                     913 k
 quota                                                              x86_64                                     1:4.09-10.el10                                                  ol10_baseos_latest                                     235 k
 quota-nls                                                          noarch                                     1:4.09-10.el10                                                  ol10_baseos_latest                                     107 k
 rpcbind                                                            x86_64                                     1.2.7-3.el10_2.1                                                ol10_baseos_latest                                      84 k
 smartmontools                                                      x86_64                                     1:7.4-9.el10                                                    ol10_baseos_latest                                     700 k
 smartmontools-selinux                                              noarch                                     1:7.4-9.el10                                                    ol10_baseos_latest                                      48 k
 sssd-nfs-idmap                                                     x86_64                                     2.12.0-3.0.1.el10_2.2                                           ol10_baseos_latest                                     122 k
 sysstat                                                            x86_64                                     12.7.6-4.0.1.el10                                               ol10_appstream                                         600 k
 xml-common                                                         noarch                                     0.6.3-65.el10                                                   ol10_appstream                                          42 k
 xorg-x11-xauth                                                     x86_64                                     1:1.1.2-8.el10                                                  ol10_appstream                                          38 k

Transaction Summary
============================================================================================================================================================================================================================================
Install  41 Packages

Total download size: 12 M
Installed size: 31 M
Downloading Packages:
(1/41): avahi-libs-0.9~rc2-2.el10.x86_64.rpm                                                                                                                                                                1.2 MB/s |  98 kB     00:00    
(2/41): bc-1.07.1-23.el10.x86_64.rpm                                                                                                                                                                        1.3 MB/s | 136 kB     00:00    
(3/41): graphite2-1.3.14-17.el10.x86_64.rpm                                                                                                                                                                 2.4 MB/s | 101 kB     00:00    
(4/41): gssproxy-0.9.2-10.el10.x86_64.rpm                                                                                                                                                                   3.0 MB/s | 126 kB     00:00    
(5/41): freetype-2.13.2-8.el10.x86_64.rpm                                                                                                                                                                   2.5 MB/s | 415 kB     00:00    
(6/41): initscripts-10.26-2.0.1.el10.x86_64.rpm                                                                                                                                                             6.6 MB/s | 290 kB     00:00    
(7/41): libev-4.33-15.el10.x86_64.rpm                                                                                                                                                                       1.4 MB/s |  64 kB     00:00    
(8/41): libnfsidmap-2.8.3-5.0.1.el10_2.x86_64.rpm                                                                                                                                                           3.0 MB/s | 139 kB     00:00    
(9/41): libnsl-2.39-128.0.1.el10_2.x86_64.rpm                                                                                                                                                               3.7 MB/s | 169 kB     00:00    
(10/41): harfbuzz-8.4.0-6.el10.x86_64.rpm                                                                                                                                                                   6.4 MB/s | 1.0 MB     00:00    
(11/41): libpng-1.6.40-11.el10_2.1.x86_64.rpm                                                                                                                                                               1.9 MB/s | 138 kB     00:00    
(12/41): libtirpc-1.3.5-1.el10.x86_64.rpm                                                                                                                                                                   1.4 MB/s | 102 kB     00:00    
(13/41): libverto-libev-0.3.2-10.el10.x86_64.rpm                                                                                                                                                            195 kB/s |  13 kB     00:00    
(14/41): net-tools-2.0-0.73.20160912git.el10.x86_64.rpm                                                                                                                                                     7.1 MB/s | 341 kB     00:00    
(15/41): nfs-utils-2.8.3-5.0.1.el10_2.x86_64.rpm                                                                                                                                                            8.4 MB/s | 615 kB     00:00    
(16/41): quota-4.09-10.el10.x86_64.rpm                                                                                                                                                                      4.7 MB/s | 235 kB     00:00    
(17/41): quota-nls-4.09-10.el10.noarch.rpm                                                                                                                                                                  2.2 MB/s | 107 kB     00:00    
(18/41): rpcbind-1.2.7-3.el10_2.1.x86_64.rpm                                                                                                                                                                1.9 MB/s |  84 kB     00:00    
(19/41): python3-setools-4.6.0-3.el10.x86_64.rpm                                                                                                                                                            6.2 MB/s | 913 kB     00:00    
(20/41): smartmontools-selinux-7.4-9.el10.noarch.rpm                                                                                                                                                        1.0 MB/s |  48 kB     00:00    
(21/41): sssd-nfs-idmap-2.12.0-3.0.1.el10_2.2.x86_64.rpm                                                                                                                                                    2.7 MB/s | 122 kB     00:00    
(22/41): smartmontools-7.4-9.el10.x86_64.rpm                                                                                                                                                                5.8 MB/s | 700 kB     00:00    
(23/41): checkpolicy-3.10-1.el10.x86_64.rpm                                                                                                                                                                 5.7 MB/s | 410 kB     00:00    
(24/41): fontconfig-2.15.0-7.el10.x86_64.rpm                                                                                                                                                                4.5 MB/s | 333 kB     00:00    
(25/41): libXi-1.8.1-7.el10_2.3.x86_64.rpm                                                                                                                                                                  1.1 MB/s |  53 kB     00:00    
(26/41): libXrender-0.9.11-8.el10_2.1.x86_64.rpm                                                                                                                                                            799 kB/s |  35 kB     00:00    
(27/41): libXtst-1.2.4-8.el10_2.1.x86_64.rpm                                                                                                                                                                522 kB/s |  24 kB     00:00    
(28/41): libxcrypt-compat-4.4.36-10.el10.x86_64.rpm                                                                                                                                                         2.0 MB/s |  90 kB     00:00    
(29/41): ksh-1.0.10-9.0.1.el10.x86_64.rpm                                                                                                                                                                   5.8 MB/s | 967 kB     00:00    
(30/41): lm_sensors-libs-3.6.0-20.el10.x86_64.rpm                                                                                                                                                           550 kB/s |  40 kB     00:00    
(31/41): oracle-database-preinstall-19c-1.0-1.el10.x86_64.rpm                                                                                                                                               479 kB/s |  35 kB     00:00    
(32/41): pcp-conf-7.0.3-5.0.2.el10_2.x86_64.rpm                                                                                                                                                             951 kB/s |  42 kB     00:00    
(33/41): policycoreutils-python-utils-3.10-2.el10_2.noarch.rpm                                                                                                                                              5.4 MB/s | 250 kB     00:00    
(34/41): python3-audit-4.0.3-5.0.1.el10.x86_64.rpm                                                                                                                                                          1.9 MB/s |  87 kB     00:00    
(35/41): python3-distro-1.9.0-5.el10.noarch.rpm                                                                                                                                                             1.4 MB/s |  66 kB     00:00    
(36/41): python3-libsemanage-3.10-1.el10.x86_64.rpm                                                                                                                                                         3.0 MB/s | 140 kB     00:00    
(37/41): pcp-libs-7.0.3-5.0.2.el10_2.x86_64.rpm                                                                                                                                                             4.9 MB/s | 805 kB     00:00    
(38/41): sysstat-12.7.6-4.0.1.el10.x86_64.rpm                                                                                                                                                                11 MB/s | 600 kB     00:00    
(39/41): xml-common-0.6.3-65.el10.noarch.rpm                                                                                                                                                                827 kB/s |  42 kB     00:00    
(40/41): xorg-x11-xauth-1.1.2-8.el10.x86_64.rpm                                                                                                                                                             903 kB/s |  38 kB     00:00    
(41/41): python3-policycoreutils-3.10-2.el10_2.noarch.rpm                                                                                                                                                    17 MB/s | 2.6 MB     00:00    
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                                                                                        12 MB/s |  12 MB     00:01     
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                                                                                                                    1/1 
  Installing       : libtirpc-1.3.5-1.el10.x86_64                                                                                                                                                                                      1/41 
  Installing       : libXi-1.8.1-7.el10_2.3.x86_64                                                                                                                                                                                     2/41 
  Installing       : libnfsidmap-1:2.8.3-5.0.1.el10_2.x86_64                                                                                                                                                                           3/41 
  Installing       : libXtst-1.2.4-8.el10_2.1.x86_64                                                                                                                                                                                   4/41 
  Running scriptlet: rpcbind-1.2.7-3.el10_2.1.x86_64                                                                                                                                                                                   5/41 
  Installing       : rpcbind-1.2.7-3.el10_2.1.x86_64                                                                                                                                                                                   5/41 
  Running scriptlet: rpcbind-1.2.7-3.el10_2.1.x86_64                                                                                                                                                                                   5/41 
Created symlink '/etc/systemd/system/multi-user.target.wants/rpcbind.service' → '/usr/lib/systemd/system/rpcbind.service'.
Created symlink '/etc/systemd/system/sockets.target.wants/rpcbind.socket' → '/usr/lib/systemd/system/rpcbind.socket'.

  Installing       : xorg-x11-xauth-1:1.1.2-8.el10.x86_64                                                                                                                                                                              6/41 
  Running scriptlet: xml-common-0.6.3-65.el10.noarch                                                                                                                                                                                   7/41 
  Installing       : xml-common-0.6.3-65.el10.noarch                                                                                                                                                                                   7/41 
  Installing       : python3-libsemanage-3.10-1.el10.x86_64                                                                                                                                                                            8/41 
  Installing       : python3-distro-1.9.0-5.el10.noarch                                                                                                                                                                                9/41 
  Installing       : python3-audit-4.0.3-5.0.1.el10.x86_64                                                                                                                                                                            10/41 
  Installing       : pcp-conf-7.0.3-5.0.2.el10_2.x86_64                                                                                                                                                                               11/41 
  Installing       : lm_sensors-libs-3.6.0-20.el10.x86_64                                                                                                                                                                             12/41 
  Installing       : libxcrypt-compat-4.4.36-10.el10.x86_64                                                                                                                                                                           13/41 
  Installing       : libXrender-0.9.11-8.el10_2.1.x86_64                                                                                                                                                                              14/41 
  Installing       : ksh-3:1.0.10-9.0.1.el10.x86_64                                                                                                                                                                                   15/41 
  Running scriptlet: ksh-3:1.0.10-9.0.1.el10.x86_64                                                                                                                                                                                   15/41 
  Installing       : checkpolicy-3.10-1.el10.x86_64                                                                                                                                                                                   16/41 
  Running scriptlet: smartmontools-selinux-1:7.4-9.el10.noarch                                                                                                                                                                        17/41 
  Installing       : smartmontools-selinux-1:7.4-9.el10.noarch                                                                                                                                                                        17/41 
  Running scriptlet: smartmontools-selinux-1:7.4-9.el10.noarch                                                                                                                                                                        17/41 
libsemanage.semanage_direct_install_info: Overriding smartmon module at lower priority 100 with module at priority 200.
Failed to set unit properties on smartd.service: Unit smartd.service not found.

  Installing       : smartmontools-1:7.4-9.el10.x86_64                                                                                                                                                                                18/41 
  Running scriptlet: smartmontools-1:7.4-9.el10.x86_64                                                                                                                                                                                18/41 
Created symlink '/etc/systemd/system/multi-user.target.wants/smartd.service' → '/usr/lib/systemd/system/smartd.service'.

  Installing       : quota-nls-1:4.09-10.el10.noarch                                                                                                                                                                                  19/41 
  Installing       : quota-1:4.09-10.el10.x86_64                                                                                                                                                                                      20/41 
  Installing       : python3-setools-4.6.0-3.el10.x86_64                                                                                                                                                                              21/41 
  Installing       : python3-policycoreutils-3.10-2.el10_2.noarch                                                                                                                                                                     22/41 
  Installing       : policycoreutils-python-utils-3.10-2.el10_2.noarch                                                                                                                                                                23/41 
  Installing       : net-tools-2.0-0.73.20160912git.el10.x86_64                                                                                                                                                                       24/41 
  Running scriptlet: net-tools-2.0-0.73.20160912git.el10.x86_64                                                                                                                                                                       24/41 
  Installing       : libpng-2:1.6.40-11.el10_2.1.x86_64                                                                                                                                                                               25/41 
  Installing       : libnsl-2.39-128.0.1.el10_2.x86_64                                                                                                                                                                                26/41 
  Installing       : libev-4.33-15.el10.x86_64                                                                                                                                                                                        27/41 
  Installing       : libverto-libev-0.3.2-10.el10.x86_64                                                                                                                                                                              28/41 
  Running scriptlet: gssproxy-0.9.2-10.el10.x86_64                                                                                                                                                                                    29/41 
  Installing       : gssproxy-0.9.2-10.el10.x86_64                                                                                                                                                                                    29/41 
  Running scriptlet: gssproxy-0.9.2-10.el10.x86_64                                                                                                                                                                                    29/41 
  Running scriptlet: nfs-utils-1:2.8.3-5.0.1.el10_2.x86_64                                                                                                                                                                            30/41 
  Installing       : nfs-utils-1:2.8.3-5.0.1.el10_2.x86_64                                                                                                                                                                            30/41 
  Running scriptlet: nfs-utils-1:2.8.3-5.0.1.el10_2.x86_64                                                                                                                                                                            30/41 
Created symlink '/etc/systemd/system/multi-user.target.wants/nfs-client.target' → '/usr/lib/systemd/system/nfs-client.target'.
Created symlink '/etc/systemd/system/remote-fs.target.wants/nfs-client.target' → '/usr/lib/systemd/system/nfs-client.target'.

  Installing       : initscripts-10.26-2.0.1.el10.x86_64                                                                                                                                                                              31/41 
  Running scriptlet: initscripts-10.26-2.0.1.el10.x86_64                                                                                                                                                                              31/41 
Created symlink '/etc/systemd/system/sysinit.target.wants/import-state.service' → '/usr/lib/systemd/system/import-state.service'.

  Installing       : graphite2-1.3.14-17.el10.x86_64                                                                                                                                                                                  32/41 
  Installing       : harfbuzz-8.4.0-6.el10.x86_64                                                                                                                                                                                     33/41 
  Installing       : freetype-2.13.2-8.el10.x86_64                                                                                                                                                                                    34/41 
  Installing       : fontconfig-2.15.0-7.el10.x86_64                                                                                                                                                                                  35/41 
  Running scriptlet: fontconfig-2.15.0-7.el10.x86_64                                                                                                                                                                                  35/41 
  Installing       : bc-1.07.1-23.el10.x86_64                                                                                                                                                                                         36/41 
  Installing       : avahi-libs-0.9~rc2-2.el10.x86_64                                                                                                                                                                                 37/41 
  Installing       : pcp-libs-7.0.3-5.0.2.el10_2.x86_64                                                                                                                                                                               38/41 
  Installing       : sysstat-12.7.6-4.0.1.el10.x86_64                                                                                                                                                                                 39/41 
  Running scriptlet: sysstat-12.7.6-4.0.1.el10.x86_64                                                                                                                                                                                 39/41 
Created symlink '/etc/systemd/system/multi-user.target.wants/sysstat.service' → '/usr/lib/systemd/system/sysstat.service'.
Created symlink '/etc/systemd/system/sysstat.service.wants/sysstat-collect.timer' → '/usr/lib/systemd/system/sysstat-collect.timer'.
Created symlink '/etc/systemd/system/sysstat.service.wants/sysstat-summary.timer' → '/usr/lib/systemd/system/sysstat-summary.timer'.
Created symlink '/etc/systemd/system/sysstat.service.wants/sysstat-rotate.timer' → '/usr/lib/systemd/system/sysstat-rotate.timer'.

  Running scriptlet: oracle-database-preinstall-19c-1.0-1.el10.x86_64                                                                                                                                                                 40/41 
  Installing       : oracle-database-preinstall-19c-1.0-1.el10.x86_64                                                                                                                                                                 40/41 
  Installing       : sssd-nfs-idmap-2.12.0-3.0.1.el10_2.2.x86_64                                                                                                                                                                      41/41 
  Running scriptlet: fontconfig-2.15.0-7.el10.x86_64                                                                                                                                                                                  41/41 
  Running scriptlet: oracle-database-preinstall-19c-1.0-1.el10.x86_64                                                                                                                                                                 41/41 
  Running scriptlet: sssd-nfs-idmap-2.12.0-3.0.1.el10_2.2.x86_64                                                                                                                                                                      41/41 

Installed:
  avahi-libs-0.9~rc2-2.el10.x86_64              bc-1.07.1-23.el10.x86_64                           checkpolicy-3.10-1.el10.x86_64               fontconfig-2.15.0-7.el10.x86_64                   freetype-2.13.2-8.el10.x86_64           
  graphite2-1.3.14-17.el10.x86_64               gssproxy-0.9.2-10.el10.x86_64                      harfbuzz-8.4.0-6.el10.x86_64                 initscripts-10.26-2.0.1.el10.x86_64               ksh-3:1.0.10-9.0.1.el10.x86_64          
  libXi-1.8.1-7.el10_2.3.x86_64                 libXrender-0.9.11-8.el10_2.1.x86_64                libXtst-1.2.4-8.el10_2.1.x86_64              libev-4.33-15.el10.x86_64                         libnfsidmap-1:2.8.3-5.0.1.el10_2.x86_64 
  libnsl-2.39-128.0.1.el10_2.x86_64             libpng-2:1.6.40-11.el10_2.1.x86_64                 libtirpc-1.3.5-1.el10.x86_64                 libverto-libev-0.3.2-10.el10.x86_64               libxcrypt-compat-4.4.36-10.el10.x86_64  
  lm_sensors-libs-3.6.0-20.el10.x86_64          net-tools-2.0-0.73.20160912git.el10.x86_64         nfs-utils-1:2.8.3-5.0.1.el10_2.x86_64        oracle-database-preinstall-19c-1.0-1.el10.x86_64  pcp-conf-7.0.3-5.0.2.el10_2.x86_64      
  pcp-libs-7.0.3-5.0.2.el10_2.x86_64            policycoreutils-python-utils-3.10-2.el10_2.noarch  python3-audit-4.0.3-5.0.1.el10.x86_64        python3-distro-1.9.0-5.el10.noarch                python3-libsemanage-3.10-1.el10.x86_64  
  python3-policycoreutils-3.10-2.el10_2.noarch  python3-setools-4.6.0-3.el10.x86_64                quota-1:4.09-10.el10.x86_64                  quota-nls-1:4.09-10.el10.noarch                   rpcbind-1.2.7-3.el10_2.1.x86_64         
  smartmontools-1:7.4-9.el10.x86_64             smartmontools-selinux-1:7.4-9.el10.noarch          sssd-nfs-idmap-2.12.0-3.0.1.el10_2.2.x86_64  sysstat-12.7.6-4.0.1.el10.x86_64                  xml-common-0.6.3-65.el10.noarch         
  xorg-x11-xauth-1:1.1.2-8.el10.x86_64         

Complete!
```

The preinstallation RPM installs required dependencies and configures several operating-system prerequisites.

First, check the enabled repositories:

```bash
[root@rac1 ~]# dnf repolist --enabled
repo id                                                                                              repo name
ol10_UEKR8                                                                                           Oracle Linux 10 UEK Release 8 (x86_64)
ol10_appstream                                                                                       Oracle Linux 10 Application Stream Packages (x86_64)
ol10_baseos_latest                                                                                   Oracle Linux 10 BaseOS Latest (x86_64)
```

Verify the installation:

```bash
[root@rac1 ~]# rpm -q oracle-database-preinstall-19c
oracle-database-preinstall-19c-1.0-1.el10.x86_64
```

**RAC2 action:** Run `dnf install -y oracle-database-preinstall-19c` and `rpm -q oracle-database-preinstall-19c` on RAC2 as well. Do not copy RAC1's displayed output and present it as RAC2 output.

**Note:** The package may create the `oracle` operating-system account and Oracle-related groups. Inspect existing accounts and groups before creating anything manually.

### 3.3 Oracle Linux 10 Required Packages

**Run the package checks on both RAC1 and RAC2.** The following `rpm -q` and `dnf install` transcript is from RAC1. If RAC2 reports any missing required packages, install **those missing packages on RAC2** too, do not assume RAC1's successful installation covers RAC2.

Oracle's Grid Infrastructure installation documentation lists the following required packages for Oracle Linux 10.

```text
bc
binutils
elfutils-libelf
fontconfig
glibc
glibc-devel
ksh
libaio
libgcc
libibverbs
libstdc++
libvirt-libs
libxcb
libX11
libXau
libXi
libXrender
libXtst
libxcrypt-compat
make
policycoreutils
policycoreutils-python-utils
smartmontools
sysstat
xz-devel
```

Oracle states that the supported `oracle-database-preinstall-19c` RPM installs these required packages and their dependencies.

If the preinstallation RPM is installed successfully, it is generally unnecessary to install the entire list again.

To inspect the package state:

```bash
[root@rac1 ~]# rpm -q \
  bc \
  binutils \
  elfutils-libelf \
  fontconfig \
  glibc \
  glibc-devel \
  ksh \
  libaio \
  libgcc \
  libibverbs \
  libstdc++ \
  libvirt-libs \
  libxcb \
  libX11 \
  libXau \
  libXi \
  libXrender \
  libXtst \
  libxcrypt-compat \
  make \
  policycoreutils \
  policycoreutils-python-utils \
  smartmontools \
  sysstat \
  xz-devel
bc-1.07.1-23.el10.x86_64
binutils-2.41-63.0.1.el10.x86_64
elfutils-libelf-0.194-2.el10_2.x86_64
fontconfig-2.15.0-7.el10.x86_64
glibc-2.39-128.0.1.el10_2.x86_64
glibc-devel-2.39-128.0.1.el10_2.x86_64
ksh-1.0.10-9.0.1.el10.x86_64
libaio-0.3.111-22.el10.x86_64
libgcc-14.3.1-4.4.0.1.el10.x86_64
package libibverbs is not installed 
libstdc++-14.3.1-4.4.0.1.el10.x86_64
package libvirt-libs is not installed 
libxcb-1.17.0-3.el10.x86_64
libX11-1.8.10-1.el10_2.1.x86_64
libXau-1.0.11-8.el10.x86_64
libXi-1.8.1-7.el10_2.3.x86_64
libXrender-0.9.11-8.el10_2.1.x86_64
libXtst-1.2.4-8.el10_2.1.x86_64
libxcrypt-compat-4.4.36-10.el10.x86_64
make-4.4.1-9.el10.x86_64
policycoreutils-3.10-2.el10_2.x86_64
policycoreutils-python-utils-3.10-2.el10_2.noarch
smartmontools-7.4-9.el10.x86_64
sysstat-12.7.6-4.0.1.el10.x86_64
package xz-devel is not installed 
```

Resolve any missing packages using the supported Oracle Linux 10 repositories.

```bash
[root@rac1 ~]# dnf install -y libibverbs libvirt-libs xz-devel
Last metadata expiration check: 0:04:26 ago on Sat 14 Nov 2026 05:38:53 PM CET.
Dependencies resolved.
============================================================================================================================================================================================================================================
 Package                                               Architecture                                    Version                                                            Repository                                                   Size
============================================================================================================================================================================================================================================
Installing:
 libibverbs                                            x86_64                                          1:61.0-2.el10_2                                                    ol10_baseos_latest                                          512 k
 libvirt-libs                                          x86_64                                          11.10.0-12.9.0.1.el10_2                                            ol10_appstream                                              5.7 M
 xz-devel                                              x86_64                                          1:5.6.2-4.el10_2.1                                                 ol10_appstream                                               95 k

Transaction Summary
============================================================================================================================================================================================================================================
Install  3 Packages

Total download size: 6.3 M
Installed size: 31 M
Downloading Packages:
(1/3): xz-devel-5.6.2-4.el10_2.1.x86_64.rpm                                                                                                                                                                 892 kB/s |  95 kB     00:00    
(2/3): libibverbs-61.0-2.el10_2.x86_64.rpm                                                                                                                                                                  3.4 MB/s | 512 kB     00:00    
(3/3): libvirt-libs-11.10.0-12.9.0.1.el10_2.x86_64.rpm                                                                                                                                                      9.1 MB/s | 5.7 MB     00:00    
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                                                                                        10 MB/s | 6.3 MB     00:00     
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                                                                                                                    1/1 
  Installing       : xz-devel-1:5.6.2-4.el10_2.1.x86_64                                                                                                                                                                                 1/3 
  Installing       : libvirt-libs-11.10.0-12.9.0.1.el10_2.x86_64                                                                                                                                                                        2/3 
  Installing       : libibverbs-1:61.0-2.el10_2.x86_64                                                                                                                                                                                  3/3 
  Running scriptlet: libibverbs-1:61.0-2.el10_2.x86_64                                                                                                                                                                                  3/3 

Installed:
  libibverbs-1:61.0-2.el10_2.x86_64                                         libvirt-libs-11.10.0-12.9.0.1.el10_2.x86_64                                         xz-devel-1:5.6.2-4.el10_2.1.x86_64                                        

Complete!
```

### 3.4 Optional Oracle Linux 10 Packages

**Review on both RAC nodes.** Install an optional package on each node only when the corresponding feature is required.

Oracle also identifies optional packages for particular components.

| Package | Purpose |
|---|---|
| `ipmiutil` | IPMI functionality |
| `net-tools` | Oracle RAC and Clusterware |
| `nfs-utils` | Oracle ACFS |
| `libnsl` | Oracle Database Client |
| `libnsl2` | Oracle Database Client |
| `libnsl2-devel` | Oracle Database Client |

Do not install the other optional packages unless the corresponding functionality is needed.

### 3.5 Configure Oracle Installation Groups and Separate Software Owners

**Run on RAC1 and RAC2 as `root`.** Oracle recommends separate installation owners: `grid` for Oracle Clusterware and ASM, and `oracle` for the RAC database. The `oracle-database-preinstall-19c` RPM has already been installed, so **do not recreate `oracle`, `oinstall`, `dba`, or any other existing group**.

Oracle's documented role-allocated group model for 19c uses the following names and example GIDs. The numbers are examples, not mandatory values. Existing GIDs must match on both nodes, do not blindly change IDs on an installed system.

| Group | Example GID | Purpose |
|---|---:|---|
| `oinstall` | 54321 | Central Oracle inventory |
| `dba` | 54322 | Database SYSDBA |
| `oper` | 54323 | Database SYSOPER (optional) |
| `backupdba` | 54324 | SYSBACKUP |
| `dgdba` | 54325 | SYSDG |
| `kmdba` | 54326 | SYSKM |
| `asmdba` | 54327 | ASM access for Grid and database owners |
| `asmoper` | 54328 | ASM SYSOPER (optional) |
| `asmadmin` | 54329 | ASM SYSASM |
| `racdba` | 54330 | SYSRAC |

Oracle references:
- [Creating Operating System Privileges Groups](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/creating-operating-system-privileges-groups.html)
- [Creating an Oracle Software Owner User](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/creating-an-oracle-software-owner-user.html)
- [Creating Identical Users and Groups on Other Cluster Nodes](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/creating-users-groups-on-other-cluster-nodes.html)

#### 3.5.1 Inspect the groups and existing `oracle` account on both nodes

```bash
[root@rac1 ~]# id oracle
uid=54321(oracle) gid=54321(oinstall) groups=54321(oinstall),54322(dba),54323(oper),54324(backupdba),54325(dgdba),54326(kmdba),54330(racdba)
[root@rac1 ~]# getent passwd oracle
oracle:x:54321:54321::/home/oracle:/bin/bash
[root@rac1 ~]# for g in oinstall dba oper backupdba dgdba kmdba asmdba asmoper asmadmin racdba; do
  getent group "$g" || echo "MISSING: $g"
done
oinstall:x:54321:oracle
dba:x:54322:oracle
oper:x:54323:oracle
backupdba:x:54324:oracle
dgdba:x:54325:oracle
kmdba:x:54326:oracle
MISSING: asmdba
MISSING: asmoper
MISSING: asmadmin
racdba:x:54330:oracle
```

Compare numeric IDs on RAC1 and RAC2. If an existing GID conflicts with Oracle's example, **use an available consistent GID on both nodes** rather than running `groupadd` against an existing name or changing IDs without assessing file ownership.

#### 3.5.2 Create only missing groups on RAC1 and RAC2

Oracle documents `groupadd -g` with the following example IDs. **Run each command only if that group is missing and the proposed GID is unused on both nodes.** The shell below performs those checks and stops rather than silently using conflicting IDs.

```bash
# Run as root on RAC1 and RAC2 after confirming the same GID plan.
[root@rac1 ~]# for entry in \
  "oper:54323" "backupdba:54324" "dgdba:54325" \
  "kmdba:54326" "asmdba:54327" "asmoper:54328" \
  "asmadmin:54329" "racdba:54330"; do
  name=${entry%%:*}
  gid=${entry##*:}
  if getent group "$name" >/dev/null; then
    echo "Already exists: $name ($(getent group "$name" | cut -d: -f3))"
  elif getent group "$gid" >/dev/null; then
    echo "GID $gid is occupied; resolve the GID plan for $name first" >&2
    exit 1
  else
    groupadd -g "$gid" "$name" || exit 1
  fi
done
Already exists: oper (54323)
Already exists: backupdba (54324)
Already exists: dgdba (54325)
Already exists: kmdba (54326)
Already exists: racdba (54330)
```

The preinstallation RPM normally supplies `oinstall`, `dba`, and `oracle`, check rather than recreating them. If any of the other groups already exists, the script leaves it unchanged. **Before proceeding, confirm the final GIDs match on both nodes.**

#### 3.5.3 Create the separate Grid Infrastructure owner on RAC1 and RAC2

Oracle's 19c documentation uses `grid` with primary group `oinstall` and secondary groups `asmadmin`, `asmdba`, and `racdba`. We also add the optional `asmoper` group to the Grid owner because this lab creates it.

First inspect the proposed UID on both nodes:

```bash
[root@rac1 ~]# getent passwd 54331
[root@rac1 ~]# id oracle
uid=54321(oracle) gid=54321(oinstall) groups=54321(oinstall),54322(dba),54323(oper),54324(backupdba),54325(dgdba),54326(kmdba),54330(racdba)
```

If `grid` does not exist and UID `54331` is available on **both** RAC nodes, create it on each:

```bash
[root@rac1 ~]# useradd -u 54331 -g oinstall -G asmadmin,asmdba,asmoper,racdba grid
[root@rac1 ~]# passwd grid
New password: 
Retype new password: 
passwd: password updated successfully
```

If the account already exists, **do not recreate it**, verify its UID, primary group, and supplementary groups, and adjust only if required:

```bash
[root@rac1 ~]# id grid
uid=54331(grid) gid=54321(oinstall) groups=54321(oinstall),54330(racdba),54327(asmdba),54328(asmoper),54329(asmadmin)
```

`54331` is an Oracle example UID, not a required value. Choose another unused UID if necessary, but use the **same numeric UID on both nodes**.

#### 3.5.4 Update the existing Database owner on RAC1 and RAC2

The preinstallation RPM created `oracle`. Retain that account, ensure its primary group is `oinstall`, and add the appropriate supplementary groups without removing existing memberships:

```bash
[root@rac1 ~]# id oracle
uid=54321(oracle) gid=54321(oinstall) groups=54321(oinstall),54322(dba),54323(oper),54324(backupdba),54325(dgdba),54326(kmdba),54330(racdba)
[root@rac1 ~]# usermod -aG dba,asmdba,backupdba,dgdba,kmdba,racdba oracle
[root@rac1 ~]# passwd oracle
New password: 
Retype new password: 
passwd: password updated successfully
[root@rac1 ~]# id oracle
uid=54321(oracle) gid=54321(oinstall) groups=54321(oinstall),54322(dba),54323(oper),54324(backupdba),54325(dgdba),54326(kmdba),54330(racdba),54327(asmdba)

```

Use `usermod -g oinstall oracle` **only if** `id oracle` shows an incorrect primary group, and first assess any existing file ownership. Do not run `useradd oracle`.

#### 3.5.5 Verify account and group consistency

On **both RAC1 and RAC2**:

```bash
[root@rac1 ~]# id grid
uid=54331(grid) gid=54321(oinstall) groups=54321(oinstall),54330(racdba),54327(asmdba),54328(asmoper),54329(asmadmin)
[root@rac1 ~]# id oracle
uid=54321(oracle) gid=54321(oinstall) groups=54321(oinstall),54322(dba),54323(oper),54324(backupdba),54325(dgdba),54326(kmdba),54330(racdba),54327(asmdba)
[root@rac1 ~]# getent group oinstall dba asmdba asmadmin asmoper racdba
oinstall:x:54321:oracle
dba:x:54322:oracle
asmdba:x:54327:grid,oracle
asmadmin:x:54329:grid
asmoper:x:54328:grid
racdba:x:54330:oracle,grid
```

Expected roles (the numeric IDs depend on your actual system):

- `grid`: primary `oinstall`; supplementary `asmadmin`, `asmdba`, `racdba` (and `asmoper` here).
- `oracle`: primary `oinstall`; supplementary `dba`, `asmdba`, `backupdba`, `dgdba`, `kmdba`, `racdba`.
- Both nodes: identical numeric UID/GID assignments for the same names.

**Installer group selections:** Grid Infrastructure OSASM = `asmadmin`, OSDBA for ASM = `asmdba`, OSOPER for ASM = `asmoper`; Database OSDBA = `dba`, OSBACKUPDBA = `backupdba`, OSDGDBA = `dgdba`, OSKMDBA = `kmdba`, OSRACDBA = `racdba`. If prompted for database OSOPER, use `oper` only if you intend to configure it.

## 3.6 Create Oracle Installation Directories on RAC1 and RAC2

Oracle recommends separate Grid Infrastructure and Database Oracle bases, with the Grid Infrastructure home located **outside both Oracle bases**. These directories are local to each RAC node and are not stored on shared ASM disks.

| Purpose | Directory | Owner |
|---|---|---|
| Grid base | `/u01/app/grid` | `grid:oinstall` |
| Grid home | `/u01/app/19.0.0/grid` | `grid:oinstall` |
| Database base | `/u01/app/oracle` | `oracle:oinstall` |
| Database home | `/u01/app/oracle/product/19.0.0/dbhome_1` | `oracle:oinstall` |

**Run the following on RAC1 and repeat on RAC2 as `root`:**

```bash
# Create Oracle installation directories
[root@rac1 ~]# mkdir -p /u01/app/{grid,19.0.0/grid,oracle/product/19.0.0/dbhome_1}

# Configure parent directories
[root@rac1 ~]# chown grid:oinstall /u01 /u01/app
[root@rac1 ~]# chmod 775 /u01 /u01/app

# Configure Grid Infrastructure directories
[root@rac1 ~]# chown -R grid:oinstall /u01/app/{grid,19.0.0}
[root@rac1 ~]# chmod 775 /u01/app/{grid,19.0.0/grid}

# Configure Oracle Database directories
[root@rac1 ~]# chown -R oracle:oinstall /u01/app/oracle
[root@rac1 ~]# chmod 775 /u01/app/oracle
```

Verify directory ownership and permissions:

```bash
[root@rac1 ~]# ls -ld /u01 /u01/app \
  /u01/app/grid \
  /u01/app/19.0.0/grid \
  /u01/app/oracle \
  /u01/app/oracle/product/19.0.0/dbhome_1
drwxrwxr-x.  5 grid   oinstall   48 Nov 14 22:15 /u01
drwxrwxr-x.  6 grid   oinstall   66 Nov 15 02:09 /u01/app
drwxrwxr-x. 73 grid   oinstall 4096 Nov 15 02:06 /u01/app/19.0.0/grid
drwxrwxr-x.  2 grid   oinstall    6 Nov 15 02:06 /u01/app/grid
drwxrwxr-x.  4 oracle oinstall   33 Nov 15 01:09 /u01/app/oracle
drwxr-xr-x.  2 oracle oinstall    6 Nov 14 22:15 /u01/app/oracle/product/19.0.0/dbhome_1
```

The `/u01` and `/u01/app` parent directories are initially owned by `grid:oinstall`. The Grid Infrastructure and Database directories are owned by their respective software installation users.

The Oracle central inventory (`/u01/app/oraInventory`) will be configured during the Grid Infrastructure installation.

> **Note:** These commands are intended for initial installation preparation. Do not recursively change ownership of the entire `/u01` directory tree after Oracle software has been installed. Oracle's root configuration scripts may adjust directory ownership and permissions during installation.

The staging directories `/u01/software` and `/u01/patches` remain **on RAC1 only**, because the cluster-aware installers launched on RAC1 distribute the prepared Grid Infrastructure and Database software to RAC2. RAC2 still requires its local installation directories and all operating system prerequisites.

Ensure that `grid` can read the staged Grid Infrastructure ZIP and patch files, and that `oracle` can read the staged Database ZIP and patch files.

### 3.7 Verify Resource Limits and Kernel Parameters

**Run every check in this section on RAC1 and RAC2 separately.** The preinstallation RPM applies settings locally, RAC1's settings do not configure RAC2.

The preinstallation RPM configures several kernel parameters and resource limits.

Inspect the current values:

```bash
[root@rac1 ~]# sysctl kernel.sem
sysctl kernel.shmmax
sysctl kernel.shmall
sysctl fs.file-max
sysctl fs.aio-max-nr
sysctl net.ipv4.ip_local_port_range
kernel.sem = 250        32000   100     128
kernel.shmmax = 4398046511104
kernel.shmall = 1073741824
fs.file-max = 6815744
fs.aio-max-nr = 4194304
net.ipv4.ip_local_port_range = 9000     65535
```

Check resource limits using fresh login sessions:

```bash
[root@rac1 ~]# su - oracle -c 'ulimit -a'
real-time non-blocking time  (microseconds, -R) unlimited
core file size              (blocks, -c) unlimited
data seg size               (kbytes, -d) unlimited
scheduling priority                 (-e) 0
file size                   (blocks, -f) unlimited
pending signals                     (-i) 45563
max locked memory           (kbytes, -l) 134217728
max memory size             (kbytes, -m) unlimited
open files                          (-n) 1024
pipe size                (512 bytes, -p) 8
POSIX message queues         (bytes, -q) 819200
real-time priority                  (-r) 0
stack size                  (kbytes, -s) 10240
cpu time                   (seconds, -t) unlimited
max user processes                  (-u) 16384
virtual memory              (kbytes, -v) unlimited
file locks                          (-x) unlimited
```

Review the configured limits:

```bash
[root@rac1 ~]# grep -R -E 'oracle' \
  /etc/security/limits.conf \
  /etc/security/limits.d/ 2>/dev/null
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for nofile soft limit is 1024
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   soft   nofile    1024
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for nofile hard limit is 65536
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   hard   nofile    65536
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for nproc soft limit is 16384
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   soft   nproc    16384
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for nproc hard limit is 16384
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   hard   nproc    16384
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for stack soft limit is 10240KB
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   soft   stack    10240
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for stack hard limit is 32768KB
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   hard   stack    32768
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for memlock hard limit is maximum of 128GB on x86_64 or 3GB on x86 OR 90 % of RAM
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   hard   memlock    134217728
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for memlock soft limit is maximum of 128GB on x86_64 or 3GB on x86 OR 90% of RAM
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   soft   memlock    134217728
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for data soft limit is 'unlimited'
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   soft   data    unlimited
/etc/security/limits.d/oracle-database-preinstall-19c.conf:# oracle-database-preinstall-19c setting for data hard limit is 'unlimited'
/etc/security/limits.d/oracle-database-preinstall-19c.conf:oracle   hard   data    unlimited
```

Compare the effective values with the current Oracle Grid Infrastructure and Database installation documentation.

Do not overwrite values installed by the Oracle preinstallation RPM with generic settings from an older Oracle Linux release.

### 3.8 Review Firewall and SELinux

**Run the firewall and SELinux checks on both RAC1 and RAC2.** Any necessary changes must be applied consistently to both nodes.

Check the firewall:

```bash
[root@rac1 ~]# systemctl is-active firewalld
active
```

Check SELinux:

```bash
[root@rac1 ~]# getenforce
Enforcing
```

Oracle RAC requires communication between the cluster nodes over the configured public and private networks.

Any firewall or SELinux changes must follow the requirements for the selected Oracle software and laboratory configuration.

Do not assume that disabling these security features is universally required.

#### 3.8.1 Configure firewalld for Oracle RAC and HAIP

Keep `firewalld` enabled. On **both RAC nodes**, add the public network, private interconnect, and Oracle HAIP address range to the trusted zone **before starting the Grid Infrastructure installer**. Without these rules, `firewalld` can interfere with communication between the cluster nodes and cause installation or cluster-service errors.

Run on **RAC1**:

```bash
[root@rac1 ~]# firewall-cmd --permanent --zone=trusted --add-source=192.168.56.0/24
[root@rac1 ~]# firewall-cmd --permanent --zone=trusted --add-source=192.168.57.0/24
[root@rac1 ~]# firewall-cmd --permanent --zone=trusted --add-source=169.254.0.0/19
[root@rac1 ~]# firewall-cmd --reload
[root@rac1 ~]# firewall-cmd --zone=trusted --list-sources
```

Run on **RAC2**:

```bash
[root@rac2 ~]# firewall-cmd --permanent --zone=trusted --add-source=192.168.56.0/24
[root@rac2 ~]# firewall-cmd --permanent --zone=trusted --add-source=192.168.57.0/24
[root@rac2 ~]# firewall-cmd --permanent --zone=trusted --add-source=169.254.0.0/19
[root@rac2 ~]# firewall-cmd --reload
[root@rac2 ~]# firewall-cmd --zone=trusted --list-sources
```

Verify that the trusted zone contains all three source ranges on both nodes. The HAIP range shown here is for this isolated VirtualBox lab. Trusting entire source networks permits broad access and should not be copied unchanged into a production firewall policy.

**Checkpoint:** Oracle Linux 10.2 package dependencies, software owners, groups, installation directories, resource limits, and kernel settings have been prepared on both nodes.

---

# Phase 2: Persistent ASM Storage and Cluster Prerequisites

## 4. Configure Persistent ASM Storage with Oracle ASMLib 3

Oracle ASM requires shared disks to be identifiable and accessible consistently on both cluster nodes, including after a reboot. Custom udev rules are **not mandatory**: Oracle ASMLib provides disk labeling, discovery, and managed access permissions. This lab uses **Oracle ASMLib 3** on Oracle Linux 10.2, with separate `grid` (Grid Infrastructure/ASM) and `oracle` (Database) software owners.

The five shared disks were created and partitioned in Part 1. **Do not repartition or format them here.**

| ASM disk group | Partition labels | Disk sizes | Redundancy |
|---|---|---|---|
| OCR | `OCR01`, `OCR02`, `OCR03` | 10 GiB each | NORMAL |
| DATA | `DATA01` | 100 GiB | EXTERNAL |
| FRA | `FRA01` | 50 GiB | EXTERNAL |

### 4.1 Obtain and Install the ASMLib Packages

**On RAC1 and RAC2, as `root`.**

Oracle ASMLib 3 requires two packages:

- `oracleasmlib`: the ASM userspace library. For this lab, its Oracle Linux 10 RPM was downloaded from **Oracle Software Delivery Cloud (eDelivery)** because a ULN subscription is not available.
- `oracleasm-support`: the management tools, including the `oracleasm` command. This package is available in the **public Oracle Linux 10 Addons repository**, a ULN subscription is not required.

On both nodes, the repository was present but disabled:

```text
[root@rac1 software]# dnf repolist --all | grep -Ei 'addons|asmlib'
ol10_addons            Oracle Linux 10 Addons (x86_64)                  disabled
```

Enable it on **both** nodes:

```bash
[root@rac1 software]# dnf config-manager --set-enabled ol10_addons
[root@rac1 software]# dnf makecache
Oracle Linux 10 BaseOS Latest (x86_64)                                                                                                                                                                       73 kB/s | 4.2 kB     00:00    
Oracle Linux 10 Application Stream Packages (x86_64)                                                                                                                                                        114 kB/s | 4.2 kB     00:00    
Oracle Linux 10 Addons (x86_64)                                                                                                                                                                             299 kB/s |  97 kB     00:00    
Oracle Linux 10 UEK Release 8 (x86_64)                                                                                                                                                                       88 kB/s | 3.5 kB     00:00    
Metadata cache created.
[root@rac1 software]# dnf info oracleasm-support
Last metadata expiration check: 0:00:05 ago on Sat 14 Nov 2026 10:32:19 PM CET.
Available Packages
Name         : oracleasm-support
Version      : 3.1.1
Release      : 6.el10
Architecture : src
Size         : 123 k
Source       : None
Repository   : ol10_addons
Summary      : The Oracle Automatic Storage Management support programs.
License      : GPL
Description  : Tools to manage the Oracle Automatic Storage Management Library

Name         : oracleasm-support
Version      : 3.1.1
Release      : 6.el10
Architecture : x86_64
Size         : 135 k
Source       : oracleasm-support-3.1.1-6.el10.src.rpm
Repository   : ol10_addons
Summary      : The Oracle Automatic Storage Management support programs.
License      : GPL
Description  : Tools to manage the Oracle Automatic Storage Management Library

[root@rac1 software]# dnf install -y oracleasm-support
Last metadata expiration check: 0:00:12 ago on Sat 14 Nov 2026 10:32:19 PM CET.
Dependencies resolved.
============================================================================================================================================================================================================================================
 Package                                                       Architecture                                       Version                                                     Repository                                               Size
============================================================================================================================================================================================================================================
Installing:
 oracleasm-support                                             x86_64                                             3.1.1-6.el10                                                ol10_addons                                             135 k

Transaction Summary
============================================================================================================================================================================================================================================
Install  1 Package

Total download size: 135 k
Installed size: 324 k
Downloading Packages:
oracleasm-support-3.1.1-6.el10.x86_64.rpm                                                                                                                                                                   759 kB/s | 135 kB     00:00    
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                                                                                       752 kB/s | 135 kB     00:00     
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                                                                                                                    1/1 
  Installing       : oracleasm-support-3.1.1-6.el10.x86_64                                                                                                                                                                              1/1 
  Running scriptlet: oracleasm-support-3.1.1-6.el10.x86_64                                                                                                                                                                              1/1 
Created symlink '/etc/systemd/system/multi-user.target.wants/oracleasm.service' → '/usr/lib/systemd/system/oracleasm.service'.


Installed:
  oracleasm-support-3.1.1-6.el10.x86_64                                                                                                                                                                                                     

Complete!
```

Copy the downloaded **Oracle Linux 10** `oracleasmlib` RPM to `/u01/software` on **both** nodes, then install it using the actual filename:

```bash
[root@rac1 ~]# cd /u01/software
[root@rac1 software]# ls -l oracleasmlib*.rpm
-rw-r--r--. 1 root root 55935 May 29 16:27 oracleasmlib-3.1.3-1.el10.x86_64.rpm
[root@rac1 software]# dnf install -y ./oracleasmlib-*.rpm
Last metadata expiration check: 0:04:31 ago on Sat 14 Nov 2026 10:32:19 PM CET.
Dependencies resolved.
============================================================================================================================================================================================================================================
 Package                                                   Architecture                                        Version                                                      Repository                                                 Size
============================================================================================================================================================================================================================================
Installing:
 oracleasmlib                                              x86_64                                              3.1.3-1.el10                                                 @commandline                                               55 k

Transaction Summary
============================================================================================================================================================================================================================================
Install  1 Package

Total size: 55 k
Installed size: 114 k
Downloading Packages:
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                                                                                                                    1/1 
  Installing       : oracleasmlib-3.1.3-1.el10.x86_64                                                                                                                                                                                   1/1 
  Running scriptlet: oracleasmlib-3.1.3-1.el10.x86_64                                                                                                                                                                                   1/1 

Installed:
  oracleasmlib-3.1.3-1.el10.x86_64                                                                                                                                                                                                          

Complete!

```

Verify both packages:

```bash
[root@rac1 software]# rpm -q oracleasm-support oracleasmlib
oracleasm-support-3.1.1-6.el10.x86_64
oracleasmlib-3.1.3-1.el10.x86_64
[root@rac1 software]# uname -r
6.12.0-208.112.5.el10uek.x86_64
```

On **UEK 8**, ASMLib uses `io_uring`, no separate `oracleasm` kernel driver RPM is needed. If the installed kernel is not UEK 8, verify its support requirements before proceeding.

### 4.2 Configure ASMLib on Both Nodes

**On RAC1 and RAC2, as `root`.**

Check that the OS users and ASM access group exist:

```bash
[root@rac1 software]# id grid
uid=54331(grid) gid=54321(oinstall) groups=54321(oinstall),54330(racdba),54327(asmdba),54328(asmoper),54329(asmadmin)
[root@rac1 software]# id oracle
uid=54321(oracle) gid=54321(oinstall) groups=54321(oinstall),54322(dba),54323(oper),54324(backupdba),54325(dgdba),54326(kmdba),54330(racdba),54327(asmdba)
[root@rac1 software]# getent group asmdba
asmdba:x:54327:grid,oracle
```

The `grid` owner must have its required ASM administrative groups, and the `oracle` owner must be a member of `asmdba` as established in the user/group preparation section.

Supply these values when prompted (the exact prompts and defaults can vary with package version):

| Setting | Value |
|---|---|
| Default user | `grid` |
| Default group | `asmdba` |
| Start ASMLib on boot | `y` |
| Scan for ASM disks on boot | `y` |
| Maximum number of disks | Accept default |
| I/O filtering | Accept default unless the environment requires otherwise |

Initialize ASMLib:

```bash
[root@rac1 software]# oracleasm configure -i
Configuring the Oracle ASM system service.

This will configure the on-boot properties of the Oracle ASM system
service.  The following questions will determine whether the service
is started on boot and what permissions it will have.  The current
values will be shown in brackets ('[]').  Hitting <ENTER> without
typing an answer will keep that current value.  Ctrl-C will abort.

Default user to own the ASM disk devices []: grid
Default group to own the ASM disk devices []: asmdba
Start Oracle ASM system service on boot (y/n) [y]: 
Scan for Oracle ASM disks when starting the oracleasm service (y/n) [y]: 
Maximum number of ASM disks that can be used on system [2048]: 
Enable iofilter if kernel supports it (y/n) [y]: 
Writing Oracle ASM system service configuration: done

Configuration changes only come into effect after the Oracle ASM
system service is restarted.  Please run 'systemctl restart oracleasm'
after making changes.

WARNING: All of your Oracle and ASM instances must be stopped prior
to restarting the oracleasm service.
```

Enable and start the service:

```bash
[root@rac1 software]# systemctl enable --now oracleasm
[root@rac1 software]# oracleasm status
Checking if the oracleasm kernel module is loaded: no (not required with UEK8)
Checking if /dev/oracleasm is mounted: no (not required with UEK8)
Checking which I/O Interface is in use: io_uring (KABI_V3)
Checking if ASMLIB can be loaded: yes
Checking if io_uring is enabled: yes
Checking if io_uring is accessible to the configured DB user: yes
Checking if io_uring supports integrity passthrough: yes
Checking if ASM disks have the correct ownership and permissions: yes
Checking if ASM I/O filter is set up: yes
```

On UEK 8, `oracleasm status` should report the `io_uring` interface and successful access/permission checks. A message saying the old `oracleasm` kernel module is *not required* is normal.

ASMLib manages ownership and permissions for labeled ASM disks according to its configured user and group. **Do not apply `chmod 775` or `chmod 777` to ASM block devices**, and do not rely on manual `chown` or `chmod` commands that disappear after reboot.

### 4.3 Identify the Five Shared Partitions

**On RAC1 and RAC2, as `root`.**

```bash
[root@rac1 ~]# lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
NAME                   SIZE TYPE FSTYPE      MOUNTPOINTS MODEL         SERIAL
sda                    100G disk                         VBOX HARDDISK VB38902df0-7a6a6339
├─sda1                   1M part                                       
├─sda2                   2G part xfs         /boot                     
└─sda3                  98G part LVM2_member                           
  ├─vg_system-lv_root   10G lvm  xfs         /                         
  ├─vg_system-lv_swap  5.9G lvm  swap        [SWAP]                    
  ├─vg_system-lv_tmp     3G lvm  xfs         /tmp                      
  ├─vg_system-lv_home    5G lvm  xfs         /home                     
  └─vg_system-lv_u01    70G lvm  xfs         /u01                      
sdb                    100G disk                         VBOX HARDDISK VBc7feac04-061ed1c4
└─sdb1                 100G part                                       
sdc                     50G disk                         VBOX HARDDISK VBdf2f71c2-477b736f
└─sdc1                  50G part                                       
sdd                     10G disk                         VBOX HARDDISK VB76bae767-b762ca64
└─sdd1                  10G part                                       
sde                     10G disk                         VBOX HARDDISK VBd791c4b8-c277f058
└─sde1                  10G part                                       
sdf                     10G disk                         VBOX HARDDISK VBe2f3baa6-9da462bb
└─sdf1                  10G part                                       
sr0                     51M rom  iso9660                 VBOX CD-ROM   VB0-01f003f6
[root@rac1 ~]# ls -l /dev/disk/by-id/
total 0
lrwxrwxrwx. 1 root root  9 Nov 14 17:27 ata-VBOX_CD-ROM_VB0-01f003f6 -> ../../sr0
lrwxrwxrwx. 1 root root  9 Nov 14 17:27 ata-VBOX_HARDDISK_VB38902df0-7a6a6339 -> ../../sda
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 ata-VBOX_HARDDISK_VB38902df0-7a6a6339-part1 -> ../../sda1
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 ata-VBOX_HARDDISK_VB38902df0-7a6a6339-part2 -> ../../sda2
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 ata-VBOX_HARDDISK_VB38902df0-7a6a6339-part3 -> ../../sda3
lrwxrwxrwx. 1 root root  9 Nov 14 17:27 ata-VBOX_HARDDISK_VB76bae767-b762ca64 -> ../../sdd
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 ata-VBOX_HARDDISK_VB76bae767-b762ca64-part1 -> ../../sdd1
lrwxrwxrwx. 1 root root  9 Nov 14 17:27 ata-VBOX_HARDDISK_VBc7feac04-061ed1c4 -> ../../sdb
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 ata-VBOX_HARDDISK_VBc7feac04-061ed1c4-part1 -> ../../sdb1
lrwxrwxrwx. 1 root root  9 Nov 14 17:27 ata-VBOX_HARDDISK_VBd791c4b8-c277f058 -> ../../sde
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 ata-VBOX_HARDDISK_VBd791c4b8-c277f058-part1 -> ../../sde1
lrwxrwxrwx. 1 root root  9 Nov 14 17:27 ata-VBOX_HARDDISK_VBdf2f71c2-477b736f -> ../../sdc
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 ata-VBOX_HARDDISK_VBdf2f71c2-477b736f-part1 -> ../../sdc1
lrwxrwxrwx. 1 root root  9 Nov 14 17:27 ata-VBOX_HARDDISK_VBe2f3baa6-9da462bb -> ../../sdf
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 ata-VBOX_HARDDISK_VBe2f3baa6-9da462bb-part1 -> ../../sdf1
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-name-vg_system-lv_home -> ../../dm-3
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-name-vg_system-lv_root -> ../../dm-0
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-name-vg_system-lv_swap -> ../../dm-1
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-name-vg_system-lv_tmp -> ../../dm-2
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-name-vg_system-lv_u01 -> ../../dm-4
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-uuid-LVM-UkWpB0aPYbsFvRTT65m0ewY5etyRg3An1WYcV1zJnzEvwMTbDQD16QTMVCr2tplx -> ../../dm-1
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-uuid-LVM-UkWpB0aPYbsFvRTT65m0ewY5etyRg3An4x9ud7RJx3bESYWguDVYjZ323lydO8O3 -> ../../dm-2
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-uuid-LVM-UkWpB0aPYbsFvRTT65m0ewY5etyRg3An5qT1NUUdzr8T38d9T1lK1a8cCH34XsRO -> ../../dm-4
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-uuid-LVM-UkWpB0aPYbsFvRTT65m0ewY5etyRg3An86NLZneI39dHo0l4spVfDlz7FS1D825u -> ../../dm-0
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 dm-uuid-LVM-UkWpB0aPYbsFvRTT65m0ewY5etyRg3AnGtKiN7J4Gh3kCycZQbSDhfrgNyecHcUl -> ../../dm-3
lrwxrwxrwx. 1 root root 10 Nov 14 17:27 lvm-pv-uuid-EFE8VT-PZ4A-qJGr-3ZNg-waCv-G2q7-PTpEFa -> ../../sda3
```

Match each partition to the five shared VirtualBox disks prepared in Part 1. Check that both nodes see the **same shared disks**, even if Linux `/dev/sdX` names differ.

Record the verified partition paths for `OCR01`, `OCR02`, `OCR03`, `DATA01`, and `FRA01`. Use the persistent `/dev/disk/by-id/` partition links where available. **Do not use a whole-disk path if Part 1 prepared a partition, and do not use a filesystem or mounted device.**

### 4.4 Label the Disks Once on RAC1

**On RAC1 only, as `root`.**

ASMLib labels are written to the shared disk headers. **Do not run `createdisk` on RAC2 for the same disks.** Confirm each actual partition path before running any command below.

```bash
[root@rac1 ~]# oracleasm createdisk OCR01 /dev/disk/by-id/ata-VBOX_HARDDISK_VBe2f3baa6-9da462bb-part1
Writing disk header: done
Instantiating disk: done
[root@rac1 ~]# oracleasm createdisk OCR02 /dev/disk/by-id/ata-VBOX_HARDDISK_VBd791c4b8-c277f058-part1 
Writing disk header: done
Instantiating disk: done 
[root@rac1 ~]# oracleasm createdisk OCR03 /dev/disk/by-id/ata-VBOX_HARDDISK_VB76bae767-b762ca64-part1 
Writing disk header: done
Instantiating disk: done
[root@rac1 ~]# oracleasm createdisk DATA01 /dev/disk/by-id/ata-VBOX_HARDDISK_VBc7feac04-061ed1c4-part1 
Writing disk header: done
Instantiating disk: done
[root@rac1 ~]# oracleasm createdisk FRA01 /dev/disk/by-id/ata-VBOX_HARDDISK_VBdf2f71c2-477b736f-part1 
Writing disk header: done
Instantiating disk: done
```

**Replace every placeholder with the real partition symlink**, for example one ending in `-part1`. The paths above are templates, **not commands to run unchanged**. Disk labeling writes metadata, never label a disk that contains data to preserve.

Verify the labels:

```bash
[root@rac1 ~]# oracleasm listdisks
DATA01
FRA01
OCR01
OCR02
OCR03
[root@rac1 ~]# for disk in OCR01 OCR02 OCR03 DATA01 FRA01; do
    oracleasm querydisk "$disk"
done
Disk "OCR01" is a valid ASM disk
Disk "OCR02" is a valid ASM disk
Disk "OCR03" is a valid ASM disk
Disk "DATA01" is a valid ASM disk
Disk "FRA01" is a valid ASM disk
```

### 4.5 Discover the Labeled Disks on RAC2

**On RAC2, as `root`.**

The disks are already labeled on shared storage. Discover them rather than creating their labels again:

```bash

[root@rac2 ~]# oracleasm scandisks
Reloading disk partitions: done
Cleaning any stale ASM disks...
Setting up iofilter map for ASM disks: done
Scanning system for ASM disks...
[root@rac2 ~]# oracleasm listdisks
DATA01
FRA01
OCR01
OCR02
OCR03
[root@rac2 ~]# for disk in OCR01 OCR02 OCR03 DATA01 FRA01; do
    oracleasm querydisk "$disk"
done
Disk "OCR01" is a valid ASM disk
Disk "OCR02" is a valid ASM disk
Disk "OCR03" is a valid ASM disk
Disk "DATA01" is a valid ASM disk
Disk "FRA01" is a valid ASM disk
[root@rac1 ~]# lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL
NAME                   SIZE TYPE FSTYPE      MODEL
sda                    100G disk             VBOX HARDDISK
├─sda1                   1M part             
├─sda2                   2G part xfs         
└─sda3                  98G part LVM2_member 
  ├─vg_system-lv_root   10G lvm  xfs         
  ├─vg_system-lv_swap  5.9G lvm  swap        
  ├─vg_system-lv_tmp     3G lvm  xfs         
  ├─vg_system-lv_home    5G lvm  xfs         
  └─vg_system-lv_u01    70G lvm  xfs         
sdb                    100G disk             VBOX HARDDISK
└─sdb1                 100G part oracleasm   
sdc                     50G disk             VBOX HARDDISK
└─sdc1                  50G part oracleasm   
sdd                     10G disk             VBOX HARDDISK
└─sdd1                  10G part oracleasm   
sde                     10G disk             VBOX HARDDISK
└─sde1                  10G part oracleasm   
sdf                     10G disk             VBOX HARDDISK
└─sdf1                  10G part oracleasm   
sr0                     51M rom  iso9660     VBOX CD-ROM
```
If oracleasm listdisks returns no disks, even though oracleasm querydisk recognizes the ASM labels, refresh the udev block-device state and rescan the disks.

Run as `root` on `rac2` during initial setup, before the disks are actively in use:

```bash
[root@rac2 ~]# udevadm settle
[root@rac2 ~]# udevadm trigger --subsystem-match=block --action=change
[root@rac2 ~]# udevadm settle
[root@rac2 ~]# oracleasm scandisks
[root@rac2 ~]# oracleasm listdisks
```

**On RAC1 and RAC2**, verify discovery using the ASMLib interface:

```bash
[root@rac1 ~]# oracleasm discover
Using ASMLIB from /opt/oracle/extapi/64/asm/orcl/1/libasm.so
[ASM Library - Linux, version 3.1.3 (KABI_V3), 2026-03-25 21:52]
Discovered disk: ORCL:OCR01 [20967424 blocks (10735321088 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
Discovered disk: ORCL:OCR02 [20967424 blocks (10735321088 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
Discovered disk: ORCL:FRA01 [104853504 blocks (53684994048 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
Discovered disk: ORCL:OCR03 [20967424 blocks (10735321088 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
Discovered disk: ORCL:DATA01 [209711104 blocks (107372085248 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
[root@rac1 ~]# oracleasm status
Checking if the oracleasm kernel module is loaded: no (not required with UEK8)
Checking if /dev/oracleasm is mounted: no (not required with UEK8)
Checking which I/O Interface is in use: io_uring (KABI_V3)
Checking if ASMLIB can be loaded: yes
Checking if io_uring is enabled: yes
Checking if io_uring is accessible to the configured DB user: yes
Checking if io_uring supports integrity passthrough: yes
Checking if ASM disks have the correct ownership and permissions: yes
Checking if ASM I/O filter is set up: yes
```

Both nodes should discover all five labels. The ASM disk paths presented through ASMLib have the form:

```text
ORCL:OCR01
ORCL:OCR02
ORCL:OCR03
ORCL:DATA01
ORCL:FRA01
```

### 4.6 Verify Persistence Before Grid Infrastructure Installation

**On RAC1 and RAC2.**

Reboot the nodes during preinstallation validation. After reboot, as `root`, verify:

```bash
[root@rac1 ~]# systemctl is-enabled oracleasm
enabled
[root@rac1 ~]# systemctl is-active oracleasm
active
[root@rac1 ~]# oracleasm status
Checking if the oracleasm kernel module is loaded: no (not required with UEK8)
Checking if /dev/oracleasm is mounted: no (not required with UEK8)
Checking which I/O Interface is in use: io_uring (KABI_V3)
Checking if ASMLIB can be loaded: yes
Checking if io_uring is enabled: yes
Checking if io_uring is accessible to the configured DB user: yes
Checking if io_uring supports integrity passthrough: yes
Checking if ASM disks have the correct ownership and permissions: yes
Checking if ASM I/O filter is set up: yes
[root@rac1 ~]# oracleasm scandisks
Reloading disk partitions: done
Cleaning any stale ASM disks...
Setting up iofilter map for ASM disks: done
Scanning system for ASM disks...
[root@rac1 ~]# oracleasm listdisks
DATA01
FRA01
OCR01
OCR02
OCR03
[root@rac1 ~]# oracleasm discover
Using ASMLIB from /opt/oracle/extapi/64/asm/orcl/1/libasm.so
[ASM Library - Linux, version 3.1.3 (KABI_V3), 2026-03-25 21:52]
Discovered disk: ORCL:OCR01 [20967424 blocks (10735321088 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
Discovered disk: ORCL:OCR02 [20967424 blocks (10735321088 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
Discovered disk: ORCL:FRA01 [104853504 blocks (53684994048 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
Discovered disk: ORCL:OCR03 [20967424 blocks (10735321088 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
Discovered disk: ORCL:DATA01 [209711104 blocks (107372085248 bytes), blksz 512/512, maxio 1310720 bytes, integrity unsupported]
```

All five shared labels must remain discoverable on both nodes, and `oracleasm status` must not report an ownership, permission, or `io_uring` access problem. Resolve any discrepancy before installing Grid Infrastructure.

### References

- [Oracle ASMLib 3 — Installing and Upgrading](https://docs.oracle.com/en/operating-systems/oracle-linux/asmlib/asmlib-InstallingASMLib.html)
- [Oracle ASMLib 3 — Configuring ASMLib](https://docs.oracle.com/en/operating-systems/oracle-linux/asmlib/asmlib-ConfiguringASMLib.html)
- [Oracle Linux 10 public Addons repository](https://yum.oracle.com/repo/OracleLinux/OL10/addons/x86_64/)
- [Oracle ASMLib downloads for Oracle Linux 10](https://www.oracle.com/linux/downloads/linux-asmlib-v10-downloads.html)

---

## 5. Configure SSH and Validate Cluster Prerequisites

### 5.1 Configure SSH for the Separate Grid and Database Owners

**Configure and verify passwordless SSH separately for `grid` and `oracle`, from RAC1 and RAC2 to both nodes.** The Grid installer runs as `grid`, the Database installer runs as `oracle`. Oracle Universal Installer can configure SSH, but the following manual procedure makes connectivity explicit.

On **RAC1 and RAC2**, log in as `grid` and generate a key only if one does not exist:

```bash
[grid@rac1 ~]$ test -f ~/.ssh/id_rsa.pub || ssh-keygen -t rsa -b 3072
Generating public/private rsa key pair.
Enter file in which to save the key (/home/grid/.ssh/id_rsa): 
Created directory '/home/grid/.ssh'.
Enter passphrase for "/home/grid/.ssh/id_rsa" (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/grid/.ssh/id_rsa
Your public key has been saved in /home/grid/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:J7yIb/y9pawNG+gF0OoQTqjPWqYUL7mwOLUbftmoCKA grid@rac1.raclab.test
The key's randomart image is:
+---[RSA 3072]----+
|                 |
| .   .           |
|. o . .          |
|.o . o .         |
|o.o . . S .      |
|oo=o . + +       |
|E=*oo=o =   .    |
|*O+.+o+. B o     |
|*o++ .o.+.*.     |
+----[SHA256]-----+
[grid@rac1 ~]$ ssh-copy-id grid@rac1.raclab.test
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/grid/.ssh/id_rsa.pub"
The authenticity of host 'rac1.raclab.test (192.168.56.101)' can't be established.
ED25519 key fingerprint is SHA256:XNl03w7heZKRQqWGoqwemocbaxtBXVowljFMpgPOxog.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
grid@rac1.raclab.test's password: 

Number of key(s) added: 1

Now try logging into the machine, with: "ssh 'grid@rac1.raclab.test'"
and check to make sure that only the key(s) you wanted were added.

[grid@rac1 ~]$ ssh-copy-id grid@rac2.raclab.test
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/grid/.ssh/id_rsa.pub"
The authenticity of host 'rac2.raclab.test (192.168.56.102)' can't be established.
ED25519 key fingerprint is SHA256:CkLAA4T5hAApUeXafVM1Hu/Z3X1I1JiH9J5jJDx1YoU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
grid@rac2.raclab.test's password: 

Number of key(s) added: 1

Now try logging into the machine, with: "ssh 'grid@rac2.raclab.test'"
and check to make sure that only the key(s) you wanted were added.

[grid@rac1 ~]$ ssh rac1.raclab.test hostname
rac1.raclab.test
[grid@rac1 ~]$ ssh rac2.raclab.test hostname
rac2.raclab.test
```

On **RAC1 and RAC2**, repeat as `oracle`:

```bash
[root@rac1 ~]# su - oracle
Last login: Sat Nov 14 22:17:38 CET 2026 on pts/0
[oracle@rac1 ~]$ test -f ~/.ssh/id_rsa.pub || ssh-keygen -t rsa -b 3072
Generating public/private rsa key pair.
Enter file in which to save the key (/home/oracle/.ssh/id_rsa): 
Created directory '/home/oracle/.ssh'.
Enter passphrase for "/home/oracle/.ssh/id_rsa" (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/oracle/.ssh/id_rsa
Your public key has been saved in /home/oracle/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:KJPa/gptjLl4jgej/1q25euA5TzxiX4WOtm3i9XkAaQ oracle@rac1.raclab.test
The key's randomart image is:
+---[RSA 3072]----+
|        .        |
|       o         |
|      E .        |
|     . . .       |
|    * . S o      |
|o  % *.. + .     |
|.o* &++.. o      |
|.ooO+*+o.        |
|o==o*B*ooo       |
+----[SHA256]-----+
[oracle@rac1 ~]$ ssh-copy-id oracle@rac1.raclab.test
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/oracle/.ssh/id_rsa.pub"
The authenticity of host 'rac1.raclab.test (192.168.56.101)' can't be established.
ED25519 key fingerprint is SHA256:XNl03w7heZKRQqWGoqwemocbaxtBXVowljFMpgPOxog.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
oracle@rac1.raclab.test's password: 

Number of key(s) added: 1

Now try logging into the machine, with: "ssh 'oracle@rac1.raclab.test'"
and check to make sure that only the key(s) you wanted were added.

[oracle@rac1 ~]$ ssh-copy-id oracle@rac2.raclab.test
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/oracle/.ssh/id_rsa.pub"
The authenticity of host 'rac2.raclab.test (192.168.56.102)' can't be established.
ED25519 key fingerprint is SHA256:CkLAA4T5hAApUeXafVM1Hu/Z3X1I1JiH9J5jJDx1YoU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
oracle@rac2.raclab.test's password: 

Number of key(s) added: 1

Now try logging into the machine, with: "ssh 'oracle@rac2.raclab.test'"
and check to make sure that only the key(s) you wanted were added.

[oracle@rac1 ~]$ ssh rac1.raclab.test hostname
rac1.raclab.test
[oracle@rac1 ~]$ ssh rac2.raclab.test hostname
rac2.raclab.test
```

Verify both users' SSH connectivity **from both RAC nodes**, including each node to itself, before launching the installers.

# Phase 3: Oracle Grid Infrastructure and ASM

## 6. Install Oracle Grid Infrastructure 19c RU 19.32

Oracle Grid Infrastructure provides Oracle Clusterware and ASM services for the RAC environment.

The installation will configure both RAC nodes as members of a single cluster.

### 6.1 Extract the Grid Infrastructure Base Image

**Run on RAC1 only.** The cluster-aware Grid Infrastructure installer later distributes the software to RAC2. Do not extract a second Grid base image into RAC2's Grid home for this workflow.

On RAC1, switch to `grid`:

```bash
su - grid
```

Extract the downloaded Oracle 19c Grid Infrastructure image:

```bash
[grid@rac1 ~]$ unzip -q /u01/software/LINUX.X64_193000_grid_home.zip -d /u01/app/19.0.0/grid
```

---

### 6.3 Update OPatch

**Prepare the staged Grid home on RAC1.** The installer will distribute the prepared software as part of the cluster installation, follow the selected RU README for any node-specific OPatch requirements.

Replace the OPatch utility bundled with the original Grid Infrastructure image using the compatible version downloaded from patch `6880880`.

```bash
[grid@rac1 ~]$ mv /u01/app/19.0.0/grid/OPatch/ /u01/app/19.0.0/grid/OPatch_$(date +"%d-%m-%Y")
[grid@rac1 ~]$ unzip -q /u01/patches/p6880880_190000_Linux-x86-64.zip -d /u01/app/19.0.0/grid/
[grid@rac1 ~]$ ls -ltra /u01/app/19.0.0/grid | grep OP*
drwxr-x---. 14 grid oinstall  4096 Apr 12  2019 OPatch_15-11-2026
drwxr-xr-x.  2 grid oinstall    26 Apr 17  2019 QOpatch
drwxr-x---. 15 grid oinstall  4096 Oct 28 06:59 OPatch
```

### 6.4 Extract the Oracle 19.32 Patch Combination

**Run on RAC1 only** in the patch staging area.

Extract the downloaded Oracle 19.32 OJVM + GI RU combination archive into the patch staging directory.

Inspect the extracted files and README.

Identify:

- The GI RU patch directory.
- The included Database RU component.
- The separate OJVM RU component.
- Any mandatory one-off patches.
- The documented installation-time patching command.

For this installation, the GI RU component is expected to correspond to the selected 19.32 patch level.

```bash
[root@rac1 ~]# chown grid:oinstall /u01/patches
[root@rac1 ~]# su - grid
[grid@rac1 ~]$ cd /u01/patches/
[grid@rac1 patches]$ ll
total 3081788
-rw-r--r--. 1 grid oinstall 3021311494 Nov 15 13:59 p39618711_190000_Linux-x86-64.zip
-rw-r--r--. 1 grid oinstall  134437464 Nov 15 13:59 p6880880_190000_Linux-x86-64.zip
[grid@rac1 patches]$ unzip -q p39618711_190000_Linux-x86-64.zip
```

### 6.5 Launch the Grid Infrastructure Installer

**Run on RAC1 only as `grid`.** The Grid Infrastructure installer will configure both RAC1 and RAC2 as cluster nodes.

Oracle Grid Infrastructure 19c must be updated to the required Release Update for Oracle Linux 10.2 during installation.

Launch the installer and apply the Grid Infrastructure Release Update :

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/gridSetup.sh -applyRU /u01/patches/39618711/39467003 -applyOneOffs  /u01/patches/39618711/39467003/39526364,/u01/patches/39618711/39803650
```

**Important:** Verify that the extracted patch directory corresponds to the intended Oracle Grid Infrastructure 19c RU 19.32 and follow the patch README for any additional requirements.

Do not install the unpatched Oracle Grid Infrastructure 19.3 base release on Oracle Linux 10.2.

The Release Update (RU) patches were applied successfully to the Oracle Grid Infrastructure home. Once patching completed, the Oracle Grid Infrastructure Setup Wizard launched automatically, allowing the cluster configuration process to begin.

![Applying the Grid Infrastructure RU and launching the wizard](../screenshots/y1.png)

Once the installer starts, follow the configuration steps illustrated in the screenshots below.

### 6.6 Configure Oracle Grid Infrastructure

The following screenshots demonstrate the configuration of Oracle Grid Infrastructure for this two-node Oracle RAC environment.

Follow the screenshots in the order presented, using the cluster, network, storage, and installation settings prepared in the previous sections.

The main configuration settings for this installation are:

| Parameter | Value |
|---|---|
| Installation option | Configure Oracle Grid Infrastructure for a New Cluster |
| Cluster configuration | Configure an Oracle Standalone Cluster |
| Cluster name | `rac-cluster` |
| SCAN name | `rac-scan.raclab.test` |
| SCAN port | `1521` |
| Cluster nodes | `rac1`, `rac2` |
| Public network | `192.168.56.0/24` (`enp0s8`) |
| Private interconnect | `192.168.57.0/24` (`enp0s9`) |
| ASM disk discovery string | `ORCL:*` |
| Initial ASM disk group | `OCR` |
| OCR disks | `ORCL:OCR01`, `ORCL:OCR02`, `ORCL:OCR03` |
| OCR redundancy | NORMAL |
| Grid Infrastructure owner | `grid` |
| Oracle base | `/u01/app/grid` |
| Grid home | `/u01/app/19.0.0/grid` |
| Oracle inventory | `/u01/app/oraInventory` |

**Note:** The NAT interface (`enp0s3`) must not be configured as the RAC public network or private interconnect.

The three OCR disks must be discovered through Oracle ASMLib. The DATA and FRA disks will be configured in their respective ASM disk groups later.

#### Grid Infrastructure Configuration Screenshots

   ![New cluster installation option](../screenshots/y1.png)
   ![New cluster installation option](../screenshots/y2.png)
   ![Oracle Standalone Cluster](../screenshots/y3.png)
   ![Cluster name and SCAN configuration](../screenshots/y4.png)
   ![Add second RAC node](../screenshots/y5.png)
   ![SSH connectivity test](../screenshots/y6.png)
   ![Passwordless SSH established](../screenshots/y7.png)
   ![Public and private interface assignment](../screenshots/y8.png)
   ![Repeating network validation](../screenshots/y10.png)
   ![Oracle Flex ASM storage](../screenshots/y11.png)
   ![Management repository not configured](../screenshots/y12.png)
   ![Change ASM disk discovery string](../screenshots/y13.png)
   ![OCR disk group and three voting disks](../screenshots/y14.png)
    ![ASM password selection](../screenshots/y15.png)
    ![IPMI not configured](../screenshots/y16.png)
    ![Enterprise Manager management option](../screenshots/y17.png)
    ![ASM operating system groups](../screenshots/y18.png)
    ![Grid Infrastructure installation paths](../screenshots/y19.png)
    ![Oracle central inventory](../screenshots/y20.png)
    ![Manual root script configuration](../screenshots/y21.png)

### 6.7 Verify Installation Prerequisites

The installer checked both RAC nodes . The initial prerequisite warnings  included swap size, `compat-openssl11`, `cvuqdisk`, RPM package database, maximum locked memory, and `/dev/shm` mounted as a temporary filesystem.

![Prerequisite checks running](../screenshots/y22.png)
![Prerequisite warnings before remediation](../screenshots/y23.png)

The installer offered a generated fixup script for fixable conditions on RAC1 and RAC2. Review such scripts before execution, and do not treat them as a substitute for verifying prerequisites.

![Installer-generated fixup script](../screenshots/y24.png)

```bash
[root@rac1 ~]# /tmp/GridSetupActions2026-11-15_02-44-30PM/CVU_19_grid_2026-11-15_14-53-12_17574/runfixup.sh
All Fix-up operations were completed successfully.

[root@rac2 ~]# /tmp/GridSetupActions2026-11-15_02-44-30PM/CVU_19_grid_2026-11-15_14-53-12_17574/runfixup.sh
All Fix-up operations were completed successfully.
```

After remediation/review, the screenshot shows that swap size, `compat-openssl11`, RPM database, and `/dev/shm` were **ignored** to proceed. These were not necessarily resolved. In particular, do not install an unverified old OpenSSL compatibility RPM or create misleading library symlinks.

![Prerequisite warnings explicitly ignored](../screenshots/y25.png)

### 6.8 Review Installation and Apply Oracle Linux 10 systemd Workaround

The installation summary shows the selected cluster configuration, Oracle software paths, inventory location, and manual root script execution.

![Grid Infrastructure configuration summary](../screenshots/y26.png)

#### 6.8.1 Apply Oracle Linux 10 systemd Workaround

Oracle Grid Infrastructure 19c RU 19.32 requires a compatibility workaround in this Oracle Linux 10.2 laboratory environment.

The Oracle Grid Infrastructure startup scripts use the following command to retrieve a transient systemd service unit name:

```bash
systemd-run --system sleep 10 2>&1 | awk '{print $NF}'
```

On Oracle Linux 10, the `systemd-run` output can include an invocation ID. Consequently, the command may extract the invocation ID instead of the actual `.service` unit name, causing Oracle High Availability Services (OHASD) startup failures during root configuration.

To correct this behavior, replace the original expression with:

```bash
systemd-run --system sleep 10 2>&1 | sed -n 's/^Running as unit: \([^;]*\).*/\1/p'
```

**Apply the workaround on RAC1 after the Grid Infrastructure RU patches have been installed and before clicking Install.**

The workaround updates six Oracle Grid Infrastructure startup scripts and templates. Because the installer subsequently copies the prepared Grid home to RAC2, the modifications can be propagated automatically.

Run the following on RAC1 as `root`:

```bash
[root@rac1 ~]# python3 - <<'PY'
from pathlib import Path

home = Path("/u01/app/19.0.0/grid")

files = [
    "crs/sbs/init.ohasd.sbs",
    "crs/sbs/init.ohasd.sles.sbs",
    "crs/utl/init.ohasd",
    "crs/utl/init.ohasd.sles",
    "crs/init/init.ohasd",
    "crs/init/init.ohasd.sles",
]

old = "systemd-run --system sleep 10 2>&1 | awk '{print $NF}'"
new = r"systemd-run --system sleep 10 2>&1 | sed -n 's/^Running as unit: \([^;]*\).*/\1/p'"

for relative in files:
    path = home / relative

    if not path.is_file():
        print(f"MISSING: {path}")
        continue

    data = path.read_text()

    if old not in data:
        print(f"SKIPPED (pattern absent/already patched): {path}")
        continue

    backup = path.with_name(path.name + ".bak")

    if not backup.exists():
        backup.write_bytes(path.read_bytes())
        backup.chmod(path.stat().st_mode & 0o7777)

    path.write_text(data.replace(old, new))
    print(f"PATCHED: {path}")
PY
```

The script creates `.bak` backups and modifies only files containing the original command.

This is a laboratory compatibility workaround for Oracle Grid Infrastructure 19c on Oracle Linux 10, not an Oracle-supported patch.

#### 6.8.2 Start Grid Infrastructure Installation

After applying the workaround, return to the Oracle Grid Infrastructure Setup Wizard and click **Install**.

The installer begins configuring the Grid Infrastructure home on RAC1.

![Local Grid home installation progress](../screenshots/y27.png)

The installer then copies the Grid Infrastructure home to RAC2, including the modified startup files.

![Copying Grid home to remote node](../screenshots/y28.png)

Before executing the root configuration scripts, verify that the workaround is present on RAC2. If the modified files were not transferred, apply the same workaround on RAC2 before running `root.sh`.

### 6.9 Execute Root Scripts: Oracle Linux 10 systemd Workaround

The installer prompted for the following scripts on **both RAC1 and RAC2**. **Oracle's documented order is:** (1) run `orainstRoot.sh` on RAC1, (2) run `orainstRoot.sh` on RAC2, (3) run `root.sh` on RAC1 and **wait until it finishes successfully**, (4) run `root.sh` on RAC2 and wait until it finishes, and (5) return to the installer and click **OK**. Do **not** run `root.sh` concurrently on RAC1 and RAC2. See [Oracle 19c: Installing Oracle Standalone Cluster](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/installing-oracle-standalone-cluster.html).

```bash
# First: RAC1 central inventory
[root@rac1 ~]# /u01/app/oraInventory/orainstRoot.sh
Changing permissions of /u01/app/oraInventory.
Adding read,write permissions for group.
Removing read,write,execute permissions for world.

Changing groupname of /u01/app/oraInventory to oinstall.
The execution of the script is complete.
```

```bash
# Second: RAC2 central inventory
[root@rac2 ~]# /u01/app/oraInventory/orainstRoot.sh
Changing permissions of /u01/app/oraInventory.
Adding read,write permissions for group.
Removing read,write,execute permissions for world.

Changing groupname of /u01/app/oraInventory to oinstall.
The execution of the script is complete.
```

```bash
# Third: RAC1 Grid Infrastructure root configuration
# WAIT for this script to finish before continuing to RAC2.
[root@rac1 ~]# /u01/app/19.0.0/grid/root.sh
Performing root user operation.

The following environment variables are set as:
    ORACLE_OWNER= grid
    ORACLE_HOME=  /u01/app/19.0.0/grid

Enter the full pathname of the local bin directory: [/usr/local/bin]: 
   Copying dbhome to /usr/local/bin ...
   Copying oraenv to /usr/local/bin ...
   Copying coraenv to /usr/local/bin ...


Creating /etc/oratab file...
Entries will be added to the /etc/oratab file as needed by
Database Configuration Assistant when a database is created
Finished running generic part of root script.
Now product-specific root actions will be performed.
Relinking oracle with rac_on option
Using configuration parameter file: /u01/app/19.0.0/grid/crs/install/crsconfig_params
The log of current session can be found at:
  /u01/app/grid/crsdata/rac1/crsconfig/rootcrs_rac1_2026-11-15_03-15-59PM.log
2026/11/15 15:16:14 CLSRSC-594: Executing installation step 1 of 19: 'ValidateEnv'.
2026/11/15 15:16:15 CLSRSC-594: Executing installation step 2 of 19: 'CheckFirstNode'.
2026/11/15 15:16:16 CLSRSC-594: Executing installation step 3 of 19: 'GenSiteGUIDs'.
2026/11/15 15:16:17 CLSRSC-594: Executing installation step 4 of 19: 'SetupOSD'.
Redirecting to /bin/systemctl restart rsyslog.service
2026/11/15 15:16:18 CLSRSC-594: Executing installation step 5 of 19: 'CheckCRSConfig'.
2026/11/15 15:16:18 CLSRSC-594: Executing installation step 6 of 19: 'SetupLocalGPNP'.
2026/11/15 15:16:26 CLSRSC-594: Executing installation step 7 of 19: 'CreateRootCert'.
2026/11/15 15:16:29 CLSRSC-594: Executing installation step 8 of 19: 'ConfigOLR'.
2026/11/15 15:16:55 CLSRSC-594: Executing installation step 9 of 19: 'ConfigCHMOS'.
2026/11/15 15:16:55 CLSRSC-594: Executing installation step 10 of 19: 'CreateOHASD'.
2026/11/15 15:17:00 CLSRSC-594: Executing installation step 11 of 19: 'ConfigOHASD'.
2026/11/15 15:17:03 CLSRSC-330: Adding Clusterware entries to file 'oracle-ohasd.service'
2026/11/15 15:17:29 CLSRSC-594: Executing installation step 12 of 19: 'SetupTFA'.
2026/11/15 15:17:29 CLSRSC-594: Executing installation step 13 of 19: 'InstallAFD'.
2026/11/15 15:17:29 CLSRSC-594: Executing installation step 14 of 19: 'InstallACFS'.
2026/11/15 15:17:45 CLSRSC-594: Executing installation step 15 of 19: 'InstallKA'.
2026/11/15 15:17:50 CLSRSC-594: Executing installation step 16 of 19: 'InitConfig'.
Failed to add a watch for /run/user/0/systemd/ask-password: Permission denied
2026/11/15 15:18:48 CLSRSC-4002: Successfully installed Oracle Trace File Analyzer (TFA) Collector.

ASM has been created and started successfully.

[DBT-30001] Disk groups created successfully. Check /u01/app/grid/cfgtoollogs/asmca/asmca-261115PM031823.log for details.

2026/11/15 15:19:32 CLSRSC-482: Running command: '/u01/app/19.0.0/grid/bin/ocrconfig -upgrade grid oinstall'
CRS-4256: Updating the profile
Successful addition of voting disk bb4052f6dcf94f64bf28afcd5767ec0e.
Successful addition of voting disk a33604ce4b7e4f26bf0acca7f4096956.
Successful addition of voting disk b62a093691614f53bfc19ba95af78a53.
Successfully replaced voting disk group with +OCR.
CRS-4256: Updating the profile
CRS-4266: Voting file(s) successfully replaced
##  STATE    File Universal Id                File Name Disk group
--  -----    -----------------                --------- ---------
 1. ONLINE   bb4052f6dcf94f64bf28afcd5767ec0e (ORCL:OCR01) [OCR]
 2. ONLINE   a33604ce4b7e4f26bf0acca7f4096956 (ORCL:OCR02) [OCR]
 3. ONLINE   b62a093691614f53bfc19ba95af78a53 (ORCL:OCR03) [OCR]
Located 3 voting disk(s).
2026/11/15 15:20:16 CLSRSC-594: Executing installation step 17 of 19: 'StartCluster'.
2026/11/15 15:21:19 CLSRSC-343: Successfully started Oracle Clusterware stack
2026/11/15 15:21:19 CLSRSC-594: Executing installation step 18 of 19: 'ConfigNode'.
2026/11/15 15:22:12 CLSRSC-594: Executing installation step 19 of 19: 'PostConfig'.
2026/11/15 15:22:30 CLSRSC-325: Configure Oracle Grid Infrastructure for a Cluster ... succeeded
```

```bash
# Fourth: RAC2 Grid Infrastructure root configuration
[root@rac2 ~]# /u01/app/19.0.0/grid/root.sh
Performing root user operation.

The following environment variables are set as:
    ORACLE_OWNER= grid
    ORACLE_HOME=  /u01/app/19.0.0/grid

Enter the full pathname of the local bin directory: [/usr/local/bin]: 
   Copying dbhome to /usr/local/bin ...
   Copying oraenv to /usr/local/bin ...
   Copying coraenv to /usr/local/bin ...


Creating /etc/oratab file...
Entries will be added to the /etc/oratab file as needed by
Database Configuration Assistant when a database is created
Finished running generic part of root script.
Now product-specific root actions will be performed.
Relinking oracle with rac_on option
Using configuration parameter file: /u01/app/19.0.0/grid/crs/install/crsconfig_params
The log of current session can be found at:
  /u01/app/grid/crsdata/rac2/crsconfig/rootcrs_rac2_2026-11-15_03-29-20PM.log
2026/11/15 15:29:32 CLSRSC-594: Executing installation step 1 of 19: 'ValidateEnv'.
2026/11/15 15:29:33 CLSRSC-594: Executing installation step 2 of 19: 'CheckFirstNode'.
2026/11/15 15:29:33 CLSRSC-594: Executing installation step 3 of 19: 'GenSiteGUIDs'.
2026/11/15 15:29:34 CLSRSC-594: Executing installation step 4 of 19: 'SetupOSD'.
Redirecting to /bin/systemctl restart rsyslog.service
2026/11/15 15:29:34 CLSRSC-594: Executing installation step 5 of 19: 'CheckCRSConfig'.
2026/11/15 15:29:34 CLSRSC-594: Executing installation step 6 of 19: 'SetupLocalGPNP'.
2026/11/15 15:29:35 CLSRSC-594: Executing installation step 7 of 19: 'CreateRootCert'.
2026/11/15 15:29:35 CLSRSC-594: Executing installation step 8 of 19: 'ConfigOLR'.
2026/11/15 15:29:56 CLSRSC-594: Executing installation step 9 of 19: 'ConfigCHMOS'.
2026/11/15 15:29:56 CLSRSC-594: Executing installation step 10 of 19: 'CreateOHASD'.
2026/11/15 15:29:57 CLSRSC-594: Executing installation step 11 of 19: 'ConfigOHASD'.
2026/11/15 15:30:00 CLSRSC-330: Adding Clusterware entries to file 'oracle-ohasd.service'
2026/11/15 15:30:20 CLSRSC-594: Executing installation step 12 of 19: 'SetupTFA'.
2026/11/15 15:30:20 CLSRSC-594: Executing installation step 13 of 19: 'InstallAFD'.
2026/11/15 15:30:20 CLSRSC-594: Executing installation step 14 of 19: 'InstallACFS'.
2026/11/15 15:30:32 CLSRSC-594: Executing installation step 15 of 19: 'InstallKA'.
2026/11/15 15:30:33 CLSRSC-594: Executing installation step 16 of 19: 'InitConfig'.
2026/11/15 15:30:42 CLSRSC-594: Executing installation step 17 of 19: 'StartCluster'.
Failed to add a watch for /run/user/0/systemd/ask-password: Permission denied
2026/11/15 15:31:27 CLSRSC-343: Successfully started Oracle Clusterware stack
2026/11/15 15:31:27 CLSRSC-594: Executing installation step 18 of 19: 'ConfigNode'.
2026/11/15 15:31:33 CLSRSC-4002: Successfully installed Oracle Trace File Analyzer (TFA) Collector.
2026/11/15 15:31:36 CLSRSC-594: Executing installation step 19 of 19: 'PostConfig'.
2026/11/15 15:31:43 CLSRSC-325: Configure Oracle Grid Infrastructure for a Cluster ... succeeded
```

![Manual root configuration script prompt](../screenshots/y29.png)

![Grid Infrastructure configuration continuing](../screenshots/y30.png)

![Oracle Grid Infrastructure Finish screen ](../screenshots/y31.png)

---

## 7. Verify Oracle Clusterware

After Grid Infrastructure installation, verify the cluster state.

### 7.1 Verify Cluster Membership

As `grid`, the Grid Infrastructure owner:

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/olsnodes -n -s
rac1    1       Active
rac2    2       Active
```

Both RAC nodes should appear in the output.

### 7.2 Verify Clusterware

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/crsctl check crs
CRS-4638: Oracle High Availability Services is online
CRS-4537: Cluster Ready Services is online
CRS-4529: Cluster Synchronization Services is online
CRS-4533: Event Manager is online
```

Review the status of the Oracle Clusterware components.

### 7.3 Verify Cluster Resources

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/crsctl stat res -t
--------------------------------------------------------------------------------
Name           Target  State        Server                   State details       
--------------------------------------------------------------------------------
Local Resources
--------------------------------------------------------------------------------
ora.LISTENER.lsnr
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.chad
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.net1.network
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.ons
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.proxy_advm
               OFFLINE OFFLINE      rac1                     STABLE
               OFFLINE OFFLINE      rac2                     STABLE
--------------------------------------------------------------------------------
Cluster Resources
--------------------------------------------------------------------------------
ora.ASMNET1LSNR_ASM.lsnr(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     STABLE
      2        ONLINE  ONLINE       rac2                     STABLE
ora.LISTENER_SCAN1.lsnr
      1        ONLINE  ONLINE       rac2                     STABLE
ora.LISTENER_SCAN2.lsnr
      1        ONLINE  ONLINE       rac1                     STABLE
ora.LISTENER_SCAN3.lsnr
      1        ONLINE  ONLINE       rac1                     STABLE
ora.OCR.dg(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     STABLE
      2        ONLINE  ONLINE       rac2                     STABLE
ora.asm(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     Started,STABLE
      2        ONLINE  ONLINE       rac2                     Started,STABLE
ora.asmnet1.asmnetwork(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     STABLE
      2        ONLINE  ONLINE       rac2                     STABLE
ora.cvu
      1        ONLINE  ONLINE       rac1                     STABLE
ora.rac1.vip
      1        ONLINE  ONLINE       rac1                     STABLE
ora.rac2.vip
      1        ONLINE  ONLINE       rac2                     STABLE
ora.scan1.vip
      1        ONLINE  ONLINE       rac2                     STABLE
ora.scan2.vip
      1        ONLINE  ONLINE       rac1                     STABLE
ora.scan3.vip
      1        ONLINE  ONLINE       rac1                     STABLE
--------------------------------------------------------------------------------

```

### 7.4 Verify Voting Disks

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/crsctl query css votedisk
##  STATE    File Universal Id                File Name Disk group
--  -----    -----------------                --------- ---------
 1. ONLINE   bb4052f6dcf94f64bf28afcd5767ec0e (ORCL:OCR01) [OCR]
 2. ONLINE   a33604ce4b7e4f26bf0acca7f4096956 (ORCL:OCR02) [OCR]
 3. ONLINE   b62a093691614f53bfc19ba95af78a53 (ORCL:OCR03) [OCR]
Located 3 voting disk(s).
```

Confirm that the expected voting files are available.

### 7.5 Verify OCR

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/ocrcheck
Status of Oracle Cluster Registry is as follows :
         Version                  :          4
         Total space (kbytes)     :     901284
         Used space (kbytes)      :      84320
         Available space (kbytes) :     816964
         ID                       :   89374850
         Device/File Name         :       +OCR
                                    Device/File integrity check succeeded

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

         Cluster registry integrity check succeeded

         Logical corruption check bypassed due to non-privileged user
```

Review the OCR health information.

### 7.6 Verify ASM

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/srvctl status asm
ASM is running on rac1,rac2
```

---

## 8. Create the DATA and FRA ASM Disk Groups

The OCR disk group was configured during Grid Infrastructure installation.

The remaining shared disks will be used for database files and flash recovery area (FRA).

### 8.1 Verify the Candidate Disks

Check:

```bash
ls -l /dev/oracleasm/data01
ls -l /dev/oracleasm/fra01
```

Verify that the devices are accessible on both RAC nodes.

### 8.2 Create the DATA Disk Group

The `DATA` disk group will provide shared ASM storage for Oracle Database files across both RAC nodes.

The disk group is configured with the following parameters:

| Parameter | Value |
|---|---|
| Disk Group Name | `DATA` |
| ASM Disk | `ORCL:DATA01` |
| Capacity | 100 GiB |
| Redundancy | `EXTERNAL` |
| ASM Compatibility | `19.0` |
| Database Compatibility | `19.0` |

The disk group can be created using Oracle ASM Configuration Assistant (ASMCA) or SQL*Plus. In this installation, **SQL*Plus is used to create the disk group directly**.

#### 8.2.1 Configure the Oracle ASM Environment

On RAC1, log in as the `grid` user and configure the Oracle Grid Infrastructure environment:

```bash
[grid@rac1 ~]$ export ORACLE_HOME=/u01/app/19.0.0/grid
[grid@rac1 ~]$ export ORACLE_SID=+ASM1
[grid@rac1 ~]$ export PATH=$ORACLE_HOME/bin:$PATH
[grid@rac1 ~]$ export LD_LIBRARY_PATH=$ORACLE_HOME/lib
```

Connect to the local ASM instance with SYSASM privileges:

```bash
[grid@rac1 ~]$ sqlplus / as sysasm
```

#### 8.2.2 Verify ASM Disk Discovery

Before creating the disk group, verify that ASM can discover the shared storage devices and that the `DATA01` disk is available for use.

Execute the following query in SQL*Plus:

```sql
SQL> SET LINESIZE 200 PAGESIZE 200
SQL> COLUMN disk_group_name FORMAT A15
SQL> COLUMN disk_file_name FORMAT A25
SQL> COLUMN disk_file_fail_group FORMAT A15
SQL> COLUMN disk_file_path FORMAT A15
SQL> COLUMN mount_status FORMAT A12
SQL> COLUMN header_status FORMAT A12
SQL> COLUMN state FORMAT A10

SQL> SELECT
       NVL(a.name, '[CANDIDATE]') AS disk_group_name,
       b.path AS disk_file_path,
       b.name AS disk_file_name,
       b.failgroup AS disk_file_fail_group,
       b.mount_status,
       b.header_status,
       b.state
     FROM
       v$asm_diskgroup a
       RIGHT OUTER JOIN v$asm_disk b
         ON a.group_number = b.group_number
     ORDER BY
       disk_group_name, disk_file_path;
```

The query returned the following results:

```text
DISK_GROUP_NAME DISK_FILE_PATH  DISK_FILE_NAME            DISK_FILE_FAIL_ MOUNT_STATUS HEADER_STATU STATE
--------------- --------------- ------------------------- --------------- ------------ ------------ ----------
OCR             ORCL:OCR01      OCR01                     OCR01           CACHED       MEMBER       NORMAL
OCR             ORCL:OCR02      OCR02                     OCR02           CACHED       MEMBER       NORMAL
OCR             ORCL:OCR03      OCR03                     OCR03           CACHED       MEMBER       NORMAL
[CANDIDATE]     ORCL:DATA01                                               CLOSED       PROVISIONED  NORMAL
[CANDIDATE]     ORCL:FRA01                                                CLOSED       PROVISIONED  NORMAL
```

The results confirm that:

- The existing `OCR` disk group contains three ASM disks, all reporting `MEMBER` status.
- `ORCL:DATA01` is visible to ASM with a header status of `PROVISIONED`, indicating that it is available for disk group creation.
- `ORCL:FRA01` is also discovered and available for the FRA

### 8.2.3 Create the DATA Disk Group

After confirming that ORCL:DATA01 is available, create the DATA disk group using external redundancy:

```sql
SQL> CREATE DISKGROUP DATA EXTERNAL REDUNDANCY
     DISK 'ORCL:DATA01'
     ATTRIBUTE 'compatible.asm' = '19.0',
               'compatible.rdbms' = '19.0';

Diskgroup created.
```

### 8.3 Create the FRA Disk Group

The FRA disk group will store recovery-related files.

| Parameter | Value |
|---|---|
| Name | `FRA` |
| Disk | FRA01 |
| Capacity | 50 GiB |
| Redundancy | EXTERNAL |


```sql
SQL> CREATE DISKGROUP FRA EXTERNAL REDUNDANCY
DISK 'ORCL:FRA01'
ATTRIBUTE 'compatible.asm' = '19.0',
          'compatible.rdbms' = '19.0';

Diskgroup created.
```

#### 8.4 Verify the ASM Disk Groups

After creating the `DATA` and `FRA` disk groups, verify that all three ASM disk groups (`OCR`, `DATA`, and `FRA`) are mounted and that their associated disks are accessible.

The verification can be performed using Oracle ASM Command-Line Utility (`ASMCMD`) without connecting to SQL*Plus.

#### 8.4.1 Verify ASM Disk Group Status and Capacity

On RAC1, connect as the `grid` user and ensure that the ASM environment is configured:

List the mounted ASM disk groups:

```bash
[grid@rac1 ~]$ asmcmd lsdg
State    Type    Rebal  Sector  Logical_Sector  Block       AU  Total_MB  Free_MB  Req_mir_free_MB  Usable_file_MB  Offline_disks  Voting_files  Name
MOUNTED  EXTERN  N         512             512   4096  1048576    102398   102334                0          102334              0             N  DATA/
MOUNTED  EXTERN  N         512             512   4096  1048576     51198    51134                0           51134              0             N  FRA/
MOUNTED  NORMAL  N         512             512   4096  4194304     30708    29720            10236            9742              0             Y  OCR/
```

The `DATA` and `FRA` disk groups use external redundancy, while the `OCR` disk group uses normal redundancy with three ASM disks.

##### 8.4.3 Mount the DATA and FRA Disk Groups on RAC2

According to the Oracle Database 19c documentation, the `CREATE DISKGROUP` statement initially mounts a newly created ASM disk group only on the local ASM instance.

Because the `DATA` and `FRA` disk groups were created using SQL*Plus on RAC1, they were initially mounted only on that node. This is expected Oracle ASM behavior and does not indicate an issue with shared storage.

In a two-node Oracle RAC environment, the existing disk groups can be mounted on RAC2 using Oracle Clusterware's `srvctl` utility.

First, verify that Oracle ASMLib recognizes the shared disks on RAC2:

```bash
[root@rac2 ~]# oracleasm listdisks
DATA01
FRA01
OCR01
OCR02
OCR03
```

Check the current Clusterware status:

```bash
[root@rac2 ~]# /u01/app/19.0.0/grid/bin/srvctl status diskgroup -diskgroup DATA
Disk Group DATA is running on rac1
```

Mount the existing `DATA` and `FRA` disk groups on RAC2:

```bash
[root@rac2 ~]# /u01/app/19.0.0/grid/bin/srvctl start diskgroup -diskgroup DATA -node rac2
[root@rac2 ~]# /u01/app/19.0.0/grid/bin/srvctl start diskgroup -diskgroup FRA -node rac2
```

Both commands completed successfully without errors.

These commands mount the existing ASM disk groups on RAC2 without recreating them or modifying the underlying shared disks.

#### 8.4.4 Verify ASM Disk Groups on RAC2

After starting the disk groups, connect as the `grid` user on RAC2 and verify their status:

```bash
[grid@rac2 ~]$ asmcmd lsdg
State    Type    Rebal  Sector  Logical_Sector  Block       AU  Total_MB  Free_MB  Req_mir_free_MB  Usable_file_MB  Offline_disks  Voting_files  Name
MOUNTED  EXTERN  N         512             512   4096  1048576    102398   102290                0          102290              0             N  DATA/
MOUNTED  EXTERN  N         512             512   4096  1048576     51198    51090                0           51090              0             N  FRA/
MOUNTED  NORMAL  N         512             512   4096  4194304     30708    29720            10236            9742              0             Y  OCR/
```

All three disk groups report `0` offline disks, confirming that no ASM member disks are currently offline.

The `OCR` disk group also reports `Voting_files = Y`, indicating that it contains the Oracle Clusterware voting files.

With `DATA`, `FRA`, and `OCR` mounted on both RAC nodes, the shared ASM storage is available for the next stage of the Oracle RAC installation.

### 8.5 Verify Oracle Grid Infrastructure Release Update Version

After verifying that the `OCR`, `DATA`, and `FRA` ASM disk groups are mounted on both RAC nodes, confirm that Oracle Grid Infrastructure 19c RU 19.32 is installed consistently across the cluster.

#### 8.5.1 Verify the Grid Infrastructure Software Version

On RAC1 and RAC2, execute the following commands as the `grid` user:

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/crsctl query crs releaseversion
Oracle High Availability Services release version on the local node is [19.0.0.0.0]
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/crsctl query crs activeversion -f
Oracle Clusterware active version on the cluster is [19.0.0.0.0]. The cluster upgrade state is [NORMAL]. The cluster active patch level is [1753837251].
```

Repeat the commands on RAC2:

```bash
[grid@rac2 ~]$ /u01/app/19.0.0/grid/bin/crsctl query crs releaseversion
Oracle High Availability Services release version on the local node is [19.0.0.0.0]
[grid@rac2 ~]$ /u01/app/19.0.0/grid/bin/crsctl query crs activeversion -f
Oracle Clusterware active version on the cluster is [19.0.0.0.0]. The cluster upgrade state is [NORMAL]. The cluster active patch level is [1753837251].
```

The release version identifies the Grid Infrastructure software release, while the active version reports the cluster's active version and patch level.

#### 8.5.2 Verify the Installed Release Update Patches

Use OPatch to display the patches installed in the Grid Infrastructure home.

On RAC1:

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/OPatch/opatch lspatches
39222882;OJVM RELEASE UPDATE: 19.32.0.0.260721 (39222882)
39526364;OCW RELEASE UPDATE 19.32.0.0.0 (39526364)
39503034;ACFS RELEASE UPDATE 19.32.0.0.0 (39503034)
39472050;Database Release Update : 19.32.0.0.260721 (39472050)
39107855;TOMCAT RELEASE UPDATE 19.0.0.0.0 (39107855)
39107825;DBWLM RELEASE UPDATE 19.0.0.0.0 (39107825)
```

On RAC2:

```bash
[grid@rac2 ~]$ /u01/app/19.0.0/grid/OPatch/opatch lspatches
39222882;OJVM RELEASE UPDATE: 19.32.0.0.260721 (39222882)
39526364;OCW RELEASE UPDATE 19.32.0.0.0 (39526364)
39503034;ACFS RELEASE UPDATE 19.32.0.0.0 (39503034)
39472050;Database Release Update : 19.32.0.0.260721 (39472050)
39107855;TOMCAT RELEASE UPDATE 19.0.0.0.0 (39107855)
39107825;DBWLM RELEASE UPDATE 19.0.0.0.0 (39107825)

```

Verify that the installed patch inventory includes the expected Oracle Grid Infrastructure 19c Release Update **19.32.0.0.0** and any applicable component patches.

Both nodes should report a consistent patch inventory for their Grid Infrastructure homes.

#### 8.5.3 Verify the Grid Infrastructure Patch Level

Check the local Grid Infrastructure patch level on each node:

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/crsctl query crs softwarepatch
Oracle Clusterware patch level on node rac1 is [1753837251].
```

```bash
[grid@rac2 ~]$ /u01/app/19.0.0/grid/bin/crsctl query crs softwarepatch
Oracle Clusterware patch level on node rac2 is [1753837251].
```

Compare the reported patch levels to confirm that both RAC nodes are running the expected Grid Infrastructure patch configuration.

---

# Phase 4: Oracle Database Installation

## 9. Install Oracle Database 19c RU 19.32

After Grid Infrastructure and ASM are operational, install Oracle Database 19c software across both RAC nodes.

### 9.1 Extract the Database Base Image

**Run on RAC1 only.** The RAC Database installer will distribute the software to RAC2. The Database home directories must already exist on both nodes, but do not manually unzip the image on RAC2 for this installation path.

On RAC1, switch to `oracle`:

Extract the Oracle Database software:

```bash
[oracle@rac1 ~]$ unzip -q /u01/software/LINUX.X64_193000_db_home.zip -d /u01/app/oracle/product/19.0.0/dbhome_1
```

### 9.2 Update Database Home OPatch

**Prepare the Database home on RAC1 only**, before the RAC installer distributes it to RAC2.

Update the Database home's OPatch utility using the compatible version from patch `6880880`.

```bash
[oracle@rac1 ~]$ mv /u01/app/oracle/product/19.0.0/dbhome_1/OPatch /u01/app/oracle/product/19.0.0/dbhome_1/OPatch_$(date +"%d-%m-%Y")
[oracle@rac1 ~]$ unzip -q /u01/patches/p6880880_190000_Linux-x86-64.zip -d /u01/app/oracle/product/19.0.0/dbhome_1/
[oracle@rac1 ~]$ ls -ltra /u01/app/oracle/product/19.0.0/dbhome_1 | grep OP*
-rw-r--r--.  1 oracle oinstall  2927 Oct 14  2016 schagent.conf
drwxr-x---. 14 oracle oinstall  4096 Apr 12  2019 OPatch_15-11-2026
drwxr-xr-x.  2 oracle oinstall    26 Apr 17  2019 QOpatch
drwxr-x---. 15 oracle oinstall  4096 Oct 28 06:59 OPatch
```

### 9.3 Prepare Database Installation-Time Patching

Oracle's published Oracle Linux 10 RAC installation example uses the GI RU patch directory with the Database installer.

For the 19.32 installation, confirm the exact required patch directory and one-off patches in the corresponding README.

The fact that the GI RU includes Database RU components does not mean the separate Database home is automatically patched.

The Database installation must apply the supported RU explicitly.

### 9.4 Launch the Oracle Database Installer

Launch the Oracle Database 19c installer **on RAC1 only**, using the `oracle` operating system account. During the installation wizard, select both RAC1 and RAC2 to deploy the Oracle RAC Database software across the cluster.

#### 9.4.1 Launch the Installer with Release Update 19.32

To ensure that the Oracle Database software is patched during installation, launch `runInstaller` with the `-applyRU` option and the required one-off patches.

Execute the following command on RAC1:

```bash
[oracle@rac1 ~]$ /u01/app/oracle/product/19.0.0/dbhome_1/runInstaller -applyRU /u01/patches/39618711/39467003/39472050/ -applyOneOffs /u01/patches/39618711/39467003/39526364,/u01/patches/39618711/39222882/
```

![Installer-generated fixup script](../screenshots/r1.png)

The installer applies the specified Release Update and one-off patches to the Database home as part of the installation process.

![Installer-generated fixup script](../screenshots/r2.png)
![Installer-generated fixup script](../screenshots/r3.png)
![Installer-generated fixup script](../screenshots/r4.png)
![Installer-generated fixup script](../screenshots/r5.png)
![Installer-generated fixup script](../screenshots/r6.png)
![Installer-generated fixup script](../screenshots/r7.png)
![Installer-generated fixup script](../screenshots/r8.png)
![Installer-generated fixup script](../screenshots/r9.png)
![Installer-generated fixup script](../screenshots/r10.png)
![Installer-generated fixup script](../screenshots/r11.png)
![Installer-generated fixup script](../screenshots/r12.png)

```bash
[root@rac1 ~]# /tmp/InstallActions2026-11-15_08-40-31PM/CVU_19_oracle_2026-11-15_20-50-52_351637/runfixup.sh
All Fix-up operations were completed successfully.

[root@rac2 ~]# /tmp/InstallActions2026-11-15_08-40-31PM/CVU_19_oracle_2026-11-15_20-50-52_351637/runfixup.sh
All Fix-up operations were completed successfully.
```
![Installer-generated fixup script](../screenshots/r13.png)
![Installer-generated fixup script](../screenshots/r14.png)
![Installer-generated fixup script](../screenshots/r15.png)
![Installer-generated fixup script](../screenshots/r16.png)
```bash
[root@rac1 ~]# /u01/app/oracle/product/19.0.0/dbhome_1/root.sh
Performing root user operation.

The following environment variables are set as:
    ORACLE_OWNER= oracle
    ORACLE_HOME=  /u01/app/oracle/product/19.0.0/dbhome_1

Enter the full pathname of the local bin directory: [/usr/local/bin]: 
The contents of "dbhome" have not changed. No need to overwrite.
The contents of "oraenv" have not changed. No need to overwrite.
The contents of "coraenv" have not changed. No need to overwrite.

Entries will be added to the /etc/oratab file as needed by
Database Configuration Assistant when a database is created
Finished running generic part of root script.
Now product-specific root actions will be performed.

root@rac2 ~]# /tmp/InstallActions2026-11-15_08-40-31PM/CVU_19_oracle_2026-11-15_20-50-52_351637/runfixup.sh
All Fix-up operations were completed successfully.

[root@rac2 ~]# /u01/app/oracle/product/19.0.0/dbhome_1/root.sh
Performing root user operation.

The following environment variables are set as:
    ORACLE_OWNER= oracle
    ORACLE_HOME=  /u01/app/oracle/product/19.0.0/dbhome_1

Enter the full pathname of the local bin directory: [/usr/local/bin]: 
The contents of "dbhome" have not changed. No need to overwrite.
The contents of "oraenv" have not changed. No need to overwrite.
The contents of "coraenv" have not changed. No need to overwrite.

Entries will be added to the /etc/oratab file as needed by
Database Configuration Assistant when a database is created
Finished running generic part of root script.
Now product-specific root actions will be performed.
```
![Installer-generated fixup script](../screenshots/r17.png)


### 9.5 Verify the Installed Release Update

Check the patch inventory:

```bash
[oracle@rac1 ~]$ /u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch lspatches
39222882;OJVM RELEASE UPDATE: 19.32.0.0.260721 (39222882)
39526364;OCW RELEASE UPDATE 19.32.0.0.0 (39526364)
39472050;Database Release Update : 19.32.0.0.260721 (39472050)

OPatch succeeded.
```

Verify that the installed Database home contains the intended RU 19.32 patches and required one-offs.

---

### 10 Verify Oracle Database Binary Permissions for ASM Access

Before launching DBCA, verify the Oracle Database executable permissions on **both RAC1 and RAC2**.

During this installation, the executable had the following ownership and permissions:

```bash
[oracle@rac1 ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/bin
[oracle@rac1 bin]$ ll oracle
-rwxr-s--x. 1 oracle asmadmin 464670352 Nov 15 20:56 oracle
```

The executable belonged to the `asmadmin` group instead of `asmdba`, and its setuid permission was missing.

**Important:** In this environment, incorrect Oracle Database executable permissions were identified while troubleshooting DBCA's inability to access ASM disk groups. Although the disk groups were mounted in ASM, database creation failed with errors including:

```text
ORA-17502: ksfdcre:4 Failed to create file +DATA
ORA-15001: diskgroup "DATA" does not exist or is not mounted
ORA-15040: diskgroup is incomplete
```

#### Correct the Database executable permissions

**Run as `root` on both RAC1 and RAC2**, after confirming these are the intended permissions for the installed Oracle Database home:

```bash
[root@rac1 ~]# cd /u01/app/oracle/product/19.0.0/dbhome_1/bin
[root@rac1 bin]# chown oracle:asmdba oracle
[root@rac1 bin]# chmod 6751 oracle
```

The commands:

- Set the executable owner to `oracle`.
- Change its group to `asmdba`, the ASM access group.
- Enable the setuid and setgid permission bits.
- Set the executable permissions to `6751`.

Verify the result:

```bash
[root@rac1 trace]# ls -l /u01/app/oracle/product/19.0.0/dbhome_1/bin/oracle
-rwsr-s--x. 1 oracle asmadmin 464670352 Nov 15 20:56 /u01/app/oracle/product/19.0.0/dbhome_1/bin/oracle
```

### 10.1 Create the Two-Node Oracle RAC Database

After installing the Oracle Database software and verifying ASM disk access, launch the **Database Configuration Assistant (DBCA)** to create the two-node Oracle RAC database.

DBCA is launched from **RAC1** and configures the database across both cluster nodes.

#### GUI Requirement

**DBCA requires a working graphical environment when launched in interactive mode.**

Ensure that a graphical desktop or X11-forwarded display is available before launching DBCA.

#### Launch DBCA

```bash
[oracle@rac1 ~]$ /u01/app/oracle/product/19.0.0/dbhome_1/bin/dbca
```

## 10.2 Create the Two-Node Oracle RAC Database

![DB Create](../screenshots/z1.png)
![DB Create](../screenshots/z2.png)
![DB Create](../screenshots/z3.png)
![DB Create](../screenshots/z4.png)
![DB Create](../screenshots/z5.png)
![DB Create](../screenshots/z6.png)
![DB Create](../screenshots/z7.png)
![DB Create](../screenshots/z8.png)
![DB Create](../screenshots/z9.png)
![DB Create](../screenshots/z10.png)
![DB Create](../screenshots/z11.png)
![DB Create](../screenshots/z12.png)
![DB Create](../screenshots/z13.png)
![DB Create](../screenshots/z14.png)
![DB Create](../screenshots/z15.png)
![DB Create](../screenshots/z16.png)
![DB Create](../screenshots/z17.png)
![DB Create](../screenshots/z18.png)
![DB Create](../screenshots/z19.png)
![DB Create](../screenshots/z20.png)
![DB Create](../screenshots/z21.png)
![DB Create](../screenshots/z22.png)
![DB Create](../screenshots/z23.png)

---

# Phase 5: Final Cluster and Database Validation

## 11. Validate the Oracle RAC Database

### 11.1 Verify Database Status

As the Oracle Database owner:

```bash
[oracle@rac1 ~]$ srvctl config database -db prod
Database unique name: prod
Database name: prod
Oracle home: /u01/app/oracle/product/19.0.0/dbhome_1
Oracle user: oracle
Spfile: +DATA/PROD/PARAMETERFILE/spfile.274.1249720335
Password file: +DATA/PROD/PASSWORD/pwdprod.262.1249719213
Domain: raclab.test
Start options: open
Stop options: immediate
Database role: PRIMARY
Management policy: AUTOMATIC
Server pools: 
Disk Groups: FRA,DATA
Mount point paths: 
Services: 
Type: RAC
Start concurrency: 
Stop concurrency: 
OSDBA group: dba
OSOPER group: oper
Database instances: prod1,prod2
Configured nodes: rac1,rac2
CSS critical: no
CPU count: 0
Memory target: 0
Maximum memory: 0
Default network number for database services: 
Database is administrator managed
```

Check the database status:

```bash
[oracle@rac1 ~]$ srvctl status database -db prod
Instance prod1 is running on node rac1
Instance prod2 is running on node rac2

```

### 11.2 Connect to the Database

Enviroment:

```bash
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_BASE=/u01/app/oracle
export ORACLE_SID=prod1
export PATH=$ORACLE_HOME/bin:/usr/bin:/bin
```

Check the database:

```sql
SELECT
    name,
    open_mode,
    database_role
FROM v$database;

NAME      OPEN_MODE            DATABASE_ROLE
--------- -------------------- ----------------
PROD      READ WRITE           PRIMARY
```

### 11.3 Verify Both RAC Instances

Query the cluster-wide instance view:

```sql
SET LINESIZE 160
COL HOST_NAME FORM a20

SELECT
    inst_id,
    instance_name,
    host_name,
    status
FROM gv$instance
ORDER BY inst_id;

   INST_ID INSTANCE_NAME    HOST_NAME            STATUS
---------- ---------------- -------------------- ------------
         1 prod1            rac1.raclab.test     OPEN
         2 prod2            rac2.raclab.test     OPEN
```

Verify that both instances are represented and running.

**Screenshot placeholder:** Both RAC database instances.

### 11.4 Verify Cluster Resources

As `grid`, the Grid Infrastructure owner:

```bash
grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/olsnodes -n -s
rac1    1       Active
rac2    2       Active
```

Check the cluster resources:

[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/crsctl stat res -t
--------------------------------------------------------------------------------
Name           Target  State        Server                   State details       
--------------------------------------------------------------------------------
Local Resources
--------------------------------------------------------------------------------
ora.LISTENER.lsnr
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.chad
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.net1.network
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.ons
               ONLINE  ONLINE       rac1                     STABLE
               ONLINE  ONLINE       rac2                     STABLE
ora.proxy_advm
               OFFLINE OFFLINE      rac1                     STABLE
               OFFLINE OFFLINE      rac2                     STABLE
--------------------------------------------------------------------------------
Cluster Resources
--------------------------------------------------------------------------------
ora.ASMNET1LSNR_ASM.lsnr(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     STABLE
      2        ONLINE  ONLINE       rac2                     STABLE
ora.DATA.dg(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     STABLE
      2        ONLINE  ONLINE       rac2                     STABLE
ora.FRA.dg(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     STABLE
      2        ONLINE  ONLINE       rac2                     STABLE
ora.LISTENER_SCAN1.lsnr
      1        ONLINE  ONLINE       rac1                     STABLE
ora.LISTENER_SCAN2.lsnr
      1        ONLINE  ONLINE       rac2                     STABLE
ora.LISTENER_SCAN3.lsnr
      1        ONLINE  ONLINE       rac2                     STABLE
ora.OCR.dg(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     STABLE
      2        ONLINE  ONLINE       rac2                     STABLE
ora.asm(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     Started,STABLE
      2        ONLINE  ONLINE       rac2                     Started,STABLE
ora.asmnet1.asmnetwork(ora.asmgroup)
      1        ONLINE  ONLINE       rac1                     STABLE
      2        ONLINE  ONLINE       rac2                     STABLE
ora.cvu
      1        ONLINE  ONLINE       rac2                     STABLE
ora.prod.db
      1        ONLINE  ONLINE       rac1                     Open,HOME=/u01/app/o
                                                             racle/product/19.0.0
                                                             /dbhome_1,STABLE
      2        ONLINE  ONLINE       rac2                     Open,HOME=/u01/app/o
                                                             racle/product/19.0.0
                                                             /dbhome_1,STABLE
ora.rac1.vip
      1        ONLINE  ONLINE       rac1                     STABLE
ora.rac2.vip
      1        ONLINE  ONLINE       rac2                     STABLE
ora.scan1.vip
      1        ONLINE  ONLINE       rac1                     STABLE
ora.scan2.vip
      1        ONLINE  ONLINE       rac2                     STABLE
ora.scan3.vip
      1        ONLINE  ONLINE       rac2                     STABLE
--------------------------------------------------------------------------------
```

Verify ASM:

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/srvctl status asm
ASM is running on rac1,rac2
```

Verify SCAN:

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/srvctl status scan
SCAN VIP scan1 is enabled
SCAN VIP scan1 is running on node rac1
SCAN VIP scan2 is enabled
SCAN VIP scan2 is running on node rac2
SCAN VIP scan3 is enabled
SCAN VIP scan3 is running on node rac2
```

Verify the SCAN listeners:

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/srvctl status scan_listener
SCAN Listener LISTENER_SCAN1 is enabled
SCAN listener LISTENER_SCAN1 is running on node rac1
SCAN Listener LISTENER_SCAN2 is enabled
SCAN listener LISTENER_SCAN2 is running on node rac2
SCAN Listener LISTENER_SCAN3 is enabled
SCAN listener LISTENER_SCAN3 is running on node rac2
```

Verify the local listeners:

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/srvctl status listener
Listener LISTENER is enabled
Listener LISTENER is running on node(s): rac1,rac2
```

### 11.5 Verify OCR and Voting Disks

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/ocrcheck
Status of Oracle Cluster Registry is as follows :
         Version                  :          4
         Total space (kbytes)     :     901284
         Used space (kbytes)      :      84420
         Available space (kbytes) :     816864
         ID                       :   89374850
         Device/File Name         :       +OCR
                                    Device/File integrity check succeeded

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

                                    Device/File not configured

         Cluster registry integrity check succeeded

         Logical corruption check bypassed due to non-privileged user

```

```bash
[grid@rac1 ~]$ /u01/app/19.0.0/grid/bin/crsctl query css votedisk
##  STATE    File Universal Id                File Name Disk group
--  -----    -----------------                --------- ---------
 1. ONLINE   bb4052f6dcf94f64bf28afcd5767ec0e (ORCL:OCR01) [OCR]
 2. ONLINE   a33604ce4b7e4f26bf0acca7f4096956 (ORCL:OCR02) [OCR]
 3. ONLINE   b62a093691614f53bfc19ba95af78a53 (ORCL:OCR03) [OCR]
Located 3 voting disk(s).
```

Review the results.

### 11.6 Verify ASM Storage

Connect to ASM as an authorized administrator.

```bash
[grid@rac1 ~]$ sqlplus / as sysasm

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Nov 19 08:55:01 2026
Version 19.32.0.0.0

Copyright (c) 1982, 2026, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.32.0.0.0

SQL> 

```

Query the disk groups:

```sql
SELECT
    name,
    state,
    type,
    total_mb,
    free_mb
FROM v$asm_diskgroup
ORDER BY name;


NAME                           STATE       TYPE     TOTAL_MB    FREE_MB
------------------------------ ----------- ------ ---------- ----------
DATA                           MOUNTED     EXTERN     102398      97800
FRA                            MOUNTED     EXTERN      51198      50237
OCR                            MOUNTED     NORMAL      30708      29688

```

Verify that OCR, DATA, and FRA are mounted and accessible.

---

## 12. Final Configuration Summary

The intended laboratory configuration is:

| Component | Configuration |
|---|---|
| Virtualization | Oracle VM VirtualBox 7.1 |
| Operating system | Oracle Linux 10.2 |
| RAC nodes | `rac1`, `rac2` |
| DNS server | `rac-dns.raclab.test` |
| Public network | `192.168.56.0/24` |
| Private network | `192.168.57.0/24` |
| SCAN | `rac-scan.raclab.test` |
| Grid Infrastructure | Oracle 19c RU 19.32 |
| Oracle Database | Oracle 19c RU 19.32 |
| OPatch | Latest compatible version from patch 6880880 |
| Grid owner | `grid` (separate Grid Infrastructure owner) |
| Database owner | `oracle` (separate Database owner) |
| OCR | Three 10 GiB disks, NORMAL redundancy |
| DATA | One 100 GiB disk, EXTERNAL redundancy |
| FRA | One 50 GiB disk, EXTERNAL redundancy |
| ASM disk access | Persistent udev rules |
| Database unique name | `prod` (proposed) |
| Database instances | `prod1`, `prod2` (proposed) |

---

## Conclusion

This article continues the Oracle RAC 19c laboratory prepared in Part 1.

The installation begins with Oracle Linux 10.2-specific prerequisites and the preparation of Oracle Grid Infrastructure and Database 19c software at Release Update 19.32.

Persistent ASM device access is configured using udev rules so that the shared disks can be identified consistently on both RAC nodes.

Oracle Grid Infrastructure is then installed to provide Oracle Clusterware and ASM services.

The OCR disk group supports the cluster configuration, while the DATA and FRA disk groups provide storage for database and recovery-related files.

After Grid Infrastructure and ASM are configured, Oracle Database 19c software is installed across both nodes and DBCA is used to create the RAC database.

The final validation checks cluster membership, ASM storage, database instances, listeners, SCAN resources, and client connectivity.

The completed environment provides a foundation for studying Oracle RAC administration, cluster resource management, patching, database services, and high availability.

---

## Official Oracle Documentation

- [Oracle Grid Infrastructure Installation and Upgrade Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Supported Oracle Linux 10 Distributions for x86-64](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/supported-oracle-linux-10-distributions-for-x86-64.html)
- [Installing Oracle Database 19c on Oracle Linux 10](https://docs.oracle.com/en/database/oracle/oracle-database/19/rnrdm/installing-oracle-database-19c-oracle-linux-10-and-red-hat-enterprise-linux-10.html)
- [Applying Patches During Grid Infrastructure Installation](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/applying-patches-during-oracle-grid-infrastructure-install-or-upgrade.html)
- [Oracle Database Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/)
- [Oracle RAC Installation Guide for Linux and UNIX](https://docs.oracle.com/en/database/oracle/oracle-database/19/rilin/)
- [Oracle ASM Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle Clusterware Administration and Deployment Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/)
- [Oracle Linux 10 Documentation](https://docs.oracle.com/en/operating-systems/oracle-linux/10/)
- [My Oracle Support](https://support.oracle.com)

**Publication note:** The final article must include the exact Oracle 19.32 patch inventory, required one-off patches, installed OPatch version, actual udev properties, installation screenshots, and successful validation output from both RAC nodes.
