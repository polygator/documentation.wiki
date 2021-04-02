## INTRODUCTION

Two main components are required for GSM-card to work with Asterisk:

1. GSM-card hardware driver - __polygator-linux__
2. GSM-card Asterisk module (Asterisk channel driver) - __chan-polygator__

Installation sequence:

1. Asterisk (from source or via packet manager but with development files)
2. polygator-linux
3. chan-polygator

or 

1. polygator-linux
1. Asterisk (from source or via packet manager but with development files)
3. chan-polygator

You can install polygator-linux and Asterisk in any order. Make sure each installation was successfull (see recommended checks in our DOCs).

Get to installing __chan-polygator__ only after you have __polygator-linux__ and __Asterisk (version <= 11)__ successfully installed.

## 1. CentOS setup & GSM-board presense check

ISO Image: http://centos.mirror.omnilance.com/7.9.2009/isos/x86_64/

Installation source: http://mirrors.sonic.net/centos/7/os/x86_64/

Software Selection: Minimal install


### Optional Fixes & Checks

#### Is GSM-card present?

__yum install pciutils__

execute __lspci__ - you should see lines reading "Unassigned class [ff00]: Indigita Corporation Device bede (rev 01)" in the list for each GSM-board inserted. If you have 1 board - you should see 1 similar record in a list of other PCI-bus devices.

#### Install wget

__yum install wget__

#### Install mc

__yum install mc__

#### Disable SELINUX

__sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/sysconfig/selinux__

__sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/selinux/config__

reboot

check with __sestatus__

you should see SELinux: Disabled


## 2. Asterisk 11 setup

__standard Asterisk 11 installation procedure will be described here__

## 3. polygator-linux setup (using GIT)

Go to folder /usr/src/ (or any preffered to store source files)

__git clone https://github.com/mxmtar/polygator-linux__

__cd polygator-linux__

__./mkdist__

__make__

(!1 may be missing headers)

__make install__

(!2 may see a warning)

__depmod__

__make install_asterisk_owner_udev_rules__

### Optional Fixes & Checks

#### !1 missing headers

__yum install kernel-devel-$(uname -r)__

further assuming our kernel is 3.10.0-1160.el7.x86_64

go to /usr/src/kernels/3.10.0-1160.el7.x86_64/ 

__rm -f build__

__ln -s /usr/src/kernels/3.10.0-1160.el7.x86_64/ ./build__


#### Check 1

__after reboot__ go to folder /dev/polygator/ (it should exist already)

You should see names like ttyPG0 ttyPG1 ... ttyPG7 and sim0 sim1 ... sim7

These ttyPG* enpoints are basucally GSM-modems ready to accept AT-commands


## 4. chan-polygator setup (using GIT)

need to install libvinetic first

__cd /usr/src/__

__git clone https://github.com/mxmtar/libvinetic.git__

__cd /usr/src/libvinetic__

__autoreconf -vfi__

(!1 may have AC_PROG_LIBTO error here)

__./configure --prefix=/usr__

__make__
__make install__


Installing chan-polygator

__cd /usr/src/__

__git clone -b revert-1.7.8 https://github.com/mxmtar/chan-polygator.git__

__cd /usr/src/chan-polygator__

__autoreconf -vfi__

__./configure --prefix=/usr__

__make__

__make install__

reboot

### Optional Fixes & Checks

#### !1 error AC_PROG_LIBTOOL

configure.ac:58: error: possibly undefined macro: AC_PROG_LIBTOOL
      If this token and others are legitimate, please use m4_pattern_allow.
      See the Autoconf documentation.
autoreconf: /usr/bin/autoconf failed with exit status: 1

__yum install libtool__

#### check 1

after reboot

(having asterisk installed earlier)

connect to Asterisk with you preffered console command like __asterisk -rvv__

type __polygator__ and press [TAB] - you should see command line tips, it means polygator subsystem already present inside Asterisk


## Basic setup for testing

## FINAL NOTES