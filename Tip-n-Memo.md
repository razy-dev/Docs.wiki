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

#### chmod 777 / 복구
    ]# sudo find / -print0 | xargs -0 stat -c "chmod %a '%n'; chown -h %u:%g '%n';" | \
       ssh your.development.machine


## IntelliJ (Android Studio)
#### Apply Google Code Style
* https://raw.githubusercontent.com/davidhyk/as-googlestyle/master/googlestyle.jar
* [File] - [Import Settings..]

* you can right-click on your project then Maven > Update Snapshots.

## Eclipse
#### Switch Upper/Lower
* ctrl + shift + x | y

#### maven update
* you can right-click on your project then Maven > Update Snapshots.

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

## Git
#### Set Window ssh key
1. create key gen
2. copy key to 
  * USER_HOME/.ssh/id_rsa (다른 이름은 안된다. 오직 이 이름만 됨)
  * USER_HOME/.ssh/id_rsa_pub (다른 이름은 안된다. 오직 이 이름만 됨)
3. set public key at remote server