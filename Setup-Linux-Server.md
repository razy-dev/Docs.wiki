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