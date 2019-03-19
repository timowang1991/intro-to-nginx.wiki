Choose one to install

# Mac OS
## Prerequisites
[`homebrew`](https://docs.brew.sh/Installation) installed

```
$ cd /usr/local
$ mkdir homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C homebrew
```

## Install nginx
brew install nginx

<br />

# Linux CentOS
## Prerequisites
### check your OS version

```
$ cat /etc/*elease
CentOS Linux release 7.5.1804 (Core) 
NAME="CentOS Linux"
VERSION="7 (Core)"
```

remember your version (ver 7.5 in this case)

### [Install epel](https://www.tecmint.com/how-to-enable-epel-repository-for-rhel-centos-6-5/)
* for CentOS 6 32 Bit (do not install this if your version is >= 7)
```
$ wget http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
$ rpm -ivh epel-release-6-8.noarch.rpm
```

* for CentOS 6 64 Bit (do not install this if your version is >= 7)
```
$ wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
$ rpm -ivh epel-release-6-8.noarch.rpm
```

* for CentOS 7 64 Bit (do not install this if your version is < 7)
```
## RHEL/CentOS 7 64-Bit ##
# wget http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
# rpm -ivh epel-release-latest-7.noarch.rpm
```

* verify
```

```

## install nginx
```
yum install epel-release
```