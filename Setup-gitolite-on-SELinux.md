## Install Git 
1. Check Git package

  ```bash
  ]$ su - root
  ]# yum list installed git*
  ]# yum list git*
  ```

2. Install Git package

  ```bash
  ]$ su - root
  ]# yum install git
  ```

## Install gitolite
**gitolite setup environment**
  * GIT REPOSITOYR PATH : /data/git
  * GITOLITE ADMIN PATH : /data/git-admin

1. Create User

  ```bash
  # git repository user
  ]# adduser -d /data/git
  ]# semanage fcontext -a -t user_home_dir_t /data/git
  ]# semanage fcontext -a -t ssh_home_t "/data/git/.ssh(/.*)?"
  ]# restorecon -R -v /data/git/.ssh

  # gitolite admin user
  ]# adduser -d /data/git-admin
  ]# semanage fcontext -a -t user_home_dir_t /data/git-admin
  ]# semanage fcontext -a -t ssh_home_t "/data/git-admin/.ssh(/.*)?"
  ]# restorecon -R -v /data/git-admin/.ssh
  ```

2. git-admin ssh-keygen

  ```bash
  ]$ su - git-admin
  ]$ ssh-keygen -t rsa
  Generating public/private rsa key pair.
  Enter file in which to save the key (/data/git-admin/.ssh/id_rsa): [ENTER]
  Enter passphrase (empty for no passphrase): [ENTER]
  Enter same passphrase again: [ENTER]
  Your identification has been saved in /data/git-admin/.ssh/id_rsa.
  Your public key has been saved in /data/git-admin/.ssh/id_rsa.pub.
  The key fingerprint is:
  0d:6e:51:d2:a1:b9:cb:fe:f2:d5:04:2e:25:dd:1a:47 git-admin@your_host_name
  The key's randomart image is:
  +--[ RSA 2048]----+
  |        ..o.  E  |
  |         =.. o   |
  |        = . = o  |
  |       . = + =   |
  |        S o o .  |
  |       o . . o   |
  |        o   . .  |
  |       ..  .     |
  |        .+o      |
  +-----------------+

  ]$ su - git
  ]$ ssh-keygen -t rsa
  ...
  ```

3. Set git-admin to gitolite admin

  ```bash
  # copy git-admin's public key(id_rsa.pub)
  ]$ su - root
  ]# cp /data/git-admin/.ssh/id_rsa.pub /data/git/.ssh/git-admin.pub
  ]# chown git:git /data/git/.ssh/git-admin.pub
  ```



