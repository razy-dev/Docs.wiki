## Setup APM on SELinux

### update yum repolist (Optional)
```console
]# rpm -qa | grep webtatic-release
]# rpm -Uvh http://mirror.webtatic.com/yum/el6/latest.rpm

]# rpm -qa epel-release
]# yum list epel-release
]# yum install epel-release

]# rm -fr /var/cache/yum/*
]# yum clean all
]# yum repolist
```

* if "Error : Cannot retrieve metalink for repositroy: epel. Please verify its path and try again."
```console
]# vi /etc/yum.repos.d/epel.repo
...
#baseurl=http://download.fedoraproject.org/pub/epel/6/$basearch
mirrorlist=https://mirrors.fedoraproject.org/metalink?repo=epel-6&arch=$basearch
...

==> change to use baseurl
...
baseurl=http://download.fedoraproject.org/pub/epel/6/$basearch
#mirrorlist=https://mirrors.fedoraproject.org/metalink?repo=epel-6&arch=$basearch
...
```

### install policycoreutils
```console
]# yum provides /usr/sbin/semanage
]# yum whatprovides /usr/sbin/semanage
]# yum -y install policycoreutils-python
```

---
### setup Apache(httpd) Server
1. install httpd
```console
]# yum list httpd*
httpd.x86_64                                         2.2.15-56.el6.centos.3                                  updates

]# yum install httpd
```

2. set Group
```console
]# groupadd admin
]# gpasswd -A [YOUR_ACCOUNT] admin
]# gpasswd -a root admin
]# gpasswd -a apache admin
```

3. set DocumentRoot
```console
]# mkdir -p /data/www
```

4. set SELINUX (optional)
```console
]# semanage fcontext -a -t httpd_sys_content_t "/data/www(/.*)?"
]# chcon -Rv --user=system_u --type=httpd_sys_content_t /data/www
]# restorecon -Rv /data
```

5. add User & Web Service
```console
]# adduser -d /data/www/[ACCOUNT] -g admin [ACCOUNT]
]# chmod 750 /data/www/[ACCOUNT]

]# su - [ACCOUNT]
]# cd ~
]# mkdir [WEB.SERVICE.DOMAIN.COM]
]# cd [WEB.SERVICE.DOMAIN.COM]
]# mkdir html
]# mkdir conf
]# mkdir upload (optional)
]# chmod -R 755 ./*
```

---
### setup PHP
