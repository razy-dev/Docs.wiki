## 리눅스 보안 설정 해제

### Passwd Policy
* **패스워드 변경주기 해제**
```console
]# vi /etc/login.defs

PASS_MAX_DAYS   99999
PASS_MIN_DAYS   0
PASS_MIN_LEN    2
PASS_WARN_AGE   7

]# chage -l 계정명
]# chage -E -1 -I 0 -m 0 -M 99999 계정명
```

* **패스워드 복잡도 해제**
```console
]$ sudo vi /etc/pam.d/system-auth

#password    requisite     pam_pwquality.so try_first_pass local_users_only retry=3 authtok_type=
#password    sufficient    pam_unix.so sha512 shadow nullok try_first_pass use_authtok
password    sufficient    pam_unix.so sha512 shadow nullok try_first_pass
password    required      pam_deny.so
```

---
### SELINUX
* **SELINUX 사용 중지**(optional)
```console
]# vi /etc/sysconfig/selinux

# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
#SELINUX=enforcing
SELINUX=disabled
# SELINUXTYPE= can take one of these two values:
#     targeted - Targeted processes are protected,
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted 
```

---
### 기타 공통 설정
* **set Alias**
```console
]# vi /etc/bashrc
....

#
# Set Timeout
TMOUT=3000
readonly TMOUT
export TMOUT

#
# Aliases
alias l='ls -al'
alias df='df -hT'
```

* **set Time Zone**

```console
]# mv /etc/localtime /etc/localtime_org
]# ln -s /usr/share/zoneinfo/Asia/Seoul /etc/localtime
```


* **set Disable Root Login**
1. Create account
```console
]# adduser YOUR_ACCOUNT
]# passwd YOUR_ACCOUNT
...
```
2. disable root login
```console
]# vi /etc/ssh/sshd_config 
...
PermitRootLogin no
...

]# service sshd restart
```

---
## Disk Setup
### Create Partition
1. 현재 Disk mount 상태 확인
```console
]# df
Filesystem     Type   Size  Used Avail Use% Mounted on
/dev/sda1      ext4   233G   14G  208G   7% /
tmpfs          tmpfs  3.9G     0  3.9G   0% /dev/shm
```

2. 현재 Disk 상태 확인
```console
]# fdisk -l

Disk /dev/xvdb: 85.9 GB, 85899345920 bytes
255 heads, 63 sectors/track, 10443 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x00000000

Disk /dev/xvda: 21.5 GB, 21474836480 bytes
255 heads, 63 sectors/track, 2610 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x000a00b4
....
```

3. 새 파티션 생성
```console
]# fdisk /dev/xvdb
....

Command (m for help): n<엔터>
Command action
   e   extended
   p   primary partition (1-4)
p<엔터>
Partition number (1-4): 1<엔터>
First cylinder (1-10443, default 1): <엔터>
Using default value 1
Last cylinder, +cylinders or +size{K,M,G} (1-10443, default 10443): <엔터>
Using default value 10443
	Command (m for help): w
The partition table has been altered!
	Calling ioctl() to re-read partition table.
Syncing disks.

]# fdisk -l /dev/xvdb

Disk /dev/xvdb: 85.9 GB, 85899345920 bytes
255 heads, 63 sectors/track, 10443 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0xe8c14fdd

Device Boot      Start         End      Blocks   Id  System
/dev/xvdb1               1       10443    83883366   83  Linux
```

4. Format
```console
]# mkfs.ext4 /dev/xvdb
ke2fs 1.41.12 (17-May-2010)
Filesystem label=
OS type: Linux
...
```

---
### Disk Mount
1. Mounut 경로 생성
```console
]# cd /
]# mkdir data
```

2. 파티션 정보확인
```console
]# blkid /dev/xvdb
/dev/xvdb: UUID="40ef50c6-2c83-4cad-a5ae-0d309009b784" TYPE="ext4"
```

3. Mount 정보 등록 ([참고](http://jikime.tistory.com/448))
```console
]# vi /etc/fstab

#
LABEL=/     /           ext4    defaults,noatime  1   1
tmpfs       /dev/shm    tmpfs   defaults        0   0
devpts      /dev/pts    devpts  gid=5,mode=620  0   0
sysfs       /sys        sysfs   defaults        0   0
proc        /proc       proc    defaults        0   0
/dev/xvdb   /data       ext4    defaults,nofail 1   2

]# mount -a
]# df
Filesystem     Type   Size  Used Avail Use% Mounted on
/dev/sda1      ext4   233G   14G  208G   7% /
tmpfs          tmpfs  3.9G     0  3.9G   0% /dev/shm
/dev/sdb       ext4   917G  649M  870G   1% /data
```

4. 기본 디렉토리 생성(Optional)
```console
]# cd /data
]# mkdir www
]# mkdir webapps
]# mkdir mysql
]# mkdir git
```

---
### KT Cloud
* **CIP 설정** (optional)
```console
]# cd /etc/sysconfig/network-scripts/ 
]# cp ifcfg-eth0 ifcfg-eth1 
]# vi ifcfg-eth1
# Xen Virtual Ethernet
DEVICE=eth1
BOOTPROTO=dhcp
ONBOOT=yes

]# service network restart
]# ifconfig -a
]# route -n
```