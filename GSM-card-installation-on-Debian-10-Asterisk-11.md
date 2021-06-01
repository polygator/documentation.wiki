## (draft)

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

## 1. Debian setup & GSM-board presense check

Tested with Debian 10 netinst, also make sure you install SSH, and update the system

__apt-get update__
__apt-get upgrade__

### Optional Fixes & Checks

#### Is GSM-card present?

execute __lspci__ - you should see lines reading "Unassigned class [ff00]: Indigita Corporation Device bede (rev 01)" in the list for each GSM-board inserted. If you have 1 board - you should see 1 similar record in a list of other PCI-bus devices.

This should work even before you install any driver. In other words you should be able to see this line after GSM-boards(s) insterted and powered without any additional installs yet.

#### Install wget

__apt-get install wget__

#### Install mc (optionally)

__apt-get install mc__


## 2. Asterisk 11 setup

__apt install build-essential linux-headers-`uname -r`__

__cd usr/src/__

__wget http://downloads.asterisk.org/pub/telephony/asterisk/old-releases/asterisk-11.25.3.tar.gz__

__tar xvfz asterisk-11.25.3.tar.gz__

__cd asterisk-11.25.3__

### __!! VERY IMPORTANT: Don't do ./contrib/scripts/install_prereq install__

proceed with ./configure command inside Asterisk folder, note errors and add dependencies step by step till ./configure executes without errors

coommon list of references is:

__apt-get install termcap__

__apt-get install ncurses.dev__

__apt-get install libxml2-dev__

__apt-get install libsqlite3-dev__

once ./configure finishes without errors you can proceed to normal Asterisk install routine of your preference, basic steps are:

__make__

__make install__

__make samples__

__make config__

now you should be able to run Asterisk

## 3. polygator-linux setup (using GIT)

Go to folder /usr/src/ (or any preffered to store source files, install git with __apt-get install git__ if not installed)

__git clone https://github.com/mxmtar/polygator-linux__

__cd polygator-linux__

__./mkdist__

__make__

(may be missing headers error, solve by: __apt-get install linux-headers-amd64__)

__make install__

__depmod__


### Optional Fixes & Checks

#### Check 1

__after reboot__ go to folder /dev/polygator/ (it should exist already)

You should see names like ttyPG0 ttyPG1 ... ttyPG7 and sim0 sim1 ... sim7

These ttyPG* enpoints are basucally GSM-modems ready to accept AT-commands


## 4. chan-polygator setup (using GIT)

Utilities:

__apt-get install build-essential g++ automake autoconf gnu-standards autoconf-doc libtool gettext autoconf-archive__

Need to install libvinetic first:

__cd /usr/src/__

__git clone https://github.com/mxmtar/libvinetic.git__

(now will have /usr/src/libvinetic folder created)

Execute:

__autoreconf -vfi__

__./configure --prefix=/usr__

__make__

__make install__

__cd /usr/src/__

__git clone -b revert-1.7.8 https://github.com/mxmtar/chan-polygator.git__


Chan-polygator Installation

__cd /usr/src/chan-polygator__

__autoreconf -vfi__

__./configure --prefix=/usr__

__make__

__make install__

reboot

### Optional Fixes & Checks

#### check 1

after reboot

(having asterisk installed earlier)

connect to Asterisk with you preffered console command like __asterisk -rvv__

type __polygator__ and press [TAB] - you should see command line tips, it means polygator subsystem already present inside Asterisk

__polygator show channels__ - will show gsm-channels

## Basic setup for testing via Asterisk CLI polygator commands

1. insert simcard(s)
2. enable channel(s)
3. see if sim registered
4. allow outbound calls for GSM-channel(s)
5. allow inbound calls for GSM-channel(s)
6. save config so it applied automatically on next asterisk start

## FINAL NOTES