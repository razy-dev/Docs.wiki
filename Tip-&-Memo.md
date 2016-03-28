## LINUX
#### YUM
    ]# yum list installed PACKAGE_NAME
    ]# yum remove PACKAGE_NAME
    ]# rpm -ql PACKAGE_NAME

#### OS Version
    ]# grep . /etc/*-release

#### SELinux
    ]# ls -alZ
    ]# vi /etc/sysconfig/selinux

    ]# yum provides /usr/sbin/semanage
    ]# yum whatprovides /usr/sbin/semanage
    ]# yum -y install policycoreutils-python

    ]# mkdir -p /data/www
    ]# semanage fcontext -a -t httpd_sys_content_t "/data/www(/.*)?"
    ]# chcon -Rv --user=system_u --type=httpd_sys_content_t /data/www
    ]# restorecon -Rv /data

#### Etc
    ]# ln -s /tmp/one/two target
    ]# scp -r ./upload userid@hostname:upload_path/file_name

## IntelliJ (Android Studio)
#### Apply Google Code Style
* https://raw.githubusercontent.com/davidhyk/as-googlestyle/master/googlestyle.jar
* [File] - [Import Settings..]

## Eclipse
#### Switch Upper/Lower
* ctrl + shift + x | y

## JavaScript / JQuery
#### Event Controll
* e.preventDefault();

## MySQL
#### Create User
    mysql> use mysql;
    mysql> GRANT ALL ON [DATABASE].* to [USERID]@'%' IDENTIFIED BY '[PASSWORD]';
    mysql> GRANT ALL ON [DATABASE].* to [USERID]@'[HOST]' IDENTIFIED BY '[PASSWORD]';
    mysql> delete from user where password = '';
    mysql> FLUSH PRIVILEGES;