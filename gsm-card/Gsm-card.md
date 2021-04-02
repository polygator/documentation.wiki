# Wireless card for voice, SMS and data

![GSM card Polygator](https://user-images.githubusercontent.com/10050173/113288333-7efcb480-92f7-11eb-809c-2a29d7117314.jpg)

## Firmware type notes

You need to agree firmware type on placing the order. The manufacturer applies the firmware to hardware as a part of the manufacturing / testing process. The firmware defines the core features supported (and thus unsupported) by each device sample.

There are 3 main firmware types:

- The Voice-firmware version #1. Intended to use with Asterisk v11 (and earlier) for voice and low-load sms applications. It is compatible with Asterisk targetted branches of ploygator-linux driver and chan-polygator module.

- The Voice-firmware version #2 (under development). Intended to use with Asterisk v13 (and higher) for voice and low-load sms applications.

- The SMS-firmware. Intended for high-load sms/data applications using AT-commands. It is NOT supported by Asterisk targetted branches of polygator-linux driver and chan-polygator module.

## General Information

### [Installing as an Asterisk channel (voice/sms)](Gsm-card-asterisk)

Provides voice and SMS functionality, as well as extensive list of CLI-commands

### [Installing as a modem pool (sms/data)](Gsm-card-modem-pool)

Provides unlimited low-level access to GSM-channels with AT-commands

## Installation Manuals

### [GSM-card installation on CentOS 7 Asterisk 11 (voice/sms & optional FreePBX v13)](GSM-card-installation-on-CentOS-7-Asterisk-11)

Installing GSM-card for voice/sms applications on CentOS 7 Asterisk 11. Optional installaton of FreePBX v13 is possible.

### [GSM-card installation on Debian 10.x Asterisk 11 (voice/sms)](GSM-card-installation-on-Debian-10-Asterisk-11)

Installing GSM-card for voice/sms applications on Debian 10.x Asterisk 11