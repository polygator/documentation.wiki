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

## CentOS setup & hardware check

ISO Image: http://centos.mirror.omnilance.com/7.9.2009/isos/x86_64/

Installation source: http://mirrors.sonic.net/centos/7/os/x86_64/

Software Selection: Minimal install


### Optional Fixes & Checks

#### Is GSM-card present?

yum install pciutils

execute __lspci__ - you should see lines reading "Unassigned class [ff00]: Indigita Corporation Device bede (rev 01)" in the list for each GSM-board inserted. If you have 1 board - you should see 1 record.

#### Install wget

yum install wget

#### Install mc

yum install mc

#### Disable SELINUX

sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/sysconfig/selinux

sed -i 's/\(^SELINUX=\).*/\SELINUX=disabled/' /etc/selinux/config

reboot

check with __sestatus__

you should see SELinux: Disabled


## Asterisk 11 setup

## polygator-linux setup

## chan-polygator setup

## Basic setup for testing

## FINAL NOTES