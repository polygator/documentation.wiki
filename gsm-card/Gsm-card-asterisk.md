# Installing as Asterisk channel

## System requirements

OS: Linux
CPU: x86
Asterisk version: <=11

## Installation

Installation chan-polygator.

Requirements.

1. asterisk with development files. verison 1.6.x.x and higher.
2. polygator-linux.
3. libvinetic.

Installation.

1. Install asterisk from source or packet manager (with development files).

2. Install polygator-linux kernel modules.

Compile and install from source directory by:

- make
- make install
- depmod

For K32 ISA boards is needed additional installation for sysvinit scripts:

- make sysvinit_install

3. Install libvinetic.

Compile and install from source directory by:

- ./configure --prefix=/usr
- make
- make install

4. Install chan-polygator.

Compile and install from source directory by:

- ./configure --prefix=/path/to/asterisk/prefix
- make
or on some system
- make CFLAGS="-g -O0"
- make install

NOTE:
1. Before run configuration script you may customize some default options by editing
"defaults" file. Key and values has same reason as in CLI or configuration file.
2. chan-polygator try to discover asterisk data directory for installing firmware files.

- ./configure --prefix=/path/to/asterisk/prefix
...........
checking for asterisk directory "astdatadir"... "/path/to/asterisk/datadir"
...........

It must be directory as shown by asterisk CLI command
> core show settings
...........

Directories.

...........
  Data directory:              /path/to/asterisk/datadir
...........

If configuration script and asterisk paths is different, need specify asterisk
data directory explicit in asterisk.conf.

[directories]
astdatadir => /path/to/asterisk/datadir
...........

Remove if exist exclamation mark (!) after [directories] to enable directories
configuration sections.



Dialplan configuration with chan-polygator.

For establishing call through chan-polygator Asterisk dialplan may content next extensions.

For request channel from all active channels on all installed boards:
exten =>  0981234567,1,Dial(PGGSM/+38${EXTEN})

For request channel from channel group(trunk):
exten =>  0981234567,1,Dial(PGGSM/TRUNK[trunk]/+38${EXTEN})
or
exten =>  0981234567,1,Dial(PGGSM/TR[trunk]/+38${EXTEN})

For request channel with known name:
exten =>  0981234567,1,Dial(PGGSM/CHANNEL[channel]/+38${EXTEN})
or
exten =>  0981234567,1,Dial(PGGSM/CH[channel]/+38${EXTEN})

For request channel with known IMSI:
exten =>  0981234567,1,Dial(PGGSM/IMSI[imsi]/+38${EXTEN})

For request channel with known ICCID of SIM:
exten =>  0981234567,1,Dial(PGGSM/ICCID[iccid]/+38${EXTEN})

For request channel from specified PLMN:
exten =>  0981234567,1,Dial(PGGSM/PLMN[mccmnc]/+38${EXTEN})
where mccmnc - digital presentation of Mobile Country Code and Mobile Network Code.

## Configuration

CLI> polygator

*   channel gsm gsm-XX- **configure one of installed channel in system**

```
at - send AT command in to channel
```

```
dcr - display Dynamic Call Routing table on this channel
```

```
debug - ON/OFF debug AT command's on channel
```

```
delete trunk "name of trunk"- delete channel from trunk/trunk's
```

```
disable - power OFF channel
```

```
enable - power ON channel
```

```
get - get info of channel
```

```
power
```

```
query
```

```
restart
```

```
resume
```

```
set
```

```
suspend
```

```
ussd
```

```
sms 
```

*   config

```
copy
save
delete  
```

*   show

```
board - display all info of one of board installed in the system
Board "board-k32pci-pci-78"
 -- type = k32pci
```

```
boards - display type of all board's installed in the system
| # | Type   | Name                |
| 0 | k32pci | board-k32pci-pci-78 |    
```

```
calls - show calls
 GSM call:
| # | Channel | Line | State                    | Direction | Calling | Called        | Duration | Billing |
| 0 | chan-02 | 1    | outgoing call proceeding | outgoing  | 1032    | +380503611138 |        2 |       0 |   
```

```
channel gsm chan-XX - show info on one channel
Channel "chan-03"
 -- device = board-k32pci-pci-78-gsm3
 -- TTY device = /dev/polygator/ttyPG3
 -- SIM device = /dev/polygator/sim3
 -- module = SIM900
 -- power = on
 -- status = enabled
 -- state = run
 -- IMEI = 861785003839341
 -- SIM = inserted
 -- ICCID = 8938001780409951760F
 -- IMSI = 255017840995176
 -- operator = MTS UKR (25501)
 -- registration status = registered, home network
 -- number = +380664995176, type=international, plan=isdn
 -- RSSI = -81 dBm
 -- BER = 0.14 %
 -- call wait state = disable
 -- CLIR state = subscription
 -- CLIR status = not provisioned
 -- outgoing = allow
 -- incoming = dyn
 -- context = todts
```

```
channels - show channel's info
 GSM channels:
| # | Alias   | Device                   | Module | Status   | SIM      | Registered |
| 0 | chan-00 | board-k32pci-pci-78-gsm0 | SIM900 | disabled |          |            |
| 1 | chan-01 | board-k32pci-pci-78-gsm1 | SIM900 | disabled |          |            |
| 2 | chan-02 | board-k32pci-pci-78-gsm2 | SIM900 | enabled  | inserted | home net   |
| 3 | chan-03 | board-k32pci-pci-78-gsm3 | SIM900 | enabled  | inserted | home net   |
| 4 | chan-04 | board-k32pci-pci-78-gsm4 | SIM900 | enabled  | inserted | home net   |
| 5 | chan-05 | board-k32pci-pci-78-gsm5 | SIM900 | enabled  | inserted | home net   |
| 6 | chan-06 | board-k32pci-pci-78-gsm6 | SIM900 | enabled  | inserted | home net   |
| 7 | chan-07 | board-k32pci-pci-78-gsm7 | SIM900 | enabled  | inserted | home net   |
```

```
devinfo - display info about device's in system
 GSM channels:
| # | Alias   | Device                   | Module | Status   | Hardware      | Firmware                                 | IMEI            |
| 0 | chan-00 | board-k32pci-pci-78-gsm0 | SIM900 | disabled |               |                                          |                 |
| 1 | chan-01 | board-k32pci-pci-78-gsm1 | SIM900 | disabled |               |                                          |                 |
| 2 | chan-02 | board-k32pci-pci-78-gsm2 | SIM900 | enabled  | SIMCOM_SIM900 | Revision:1137B08SIM900M64_ST_DTMF_JD_MMS | 861785003834698 |
| 3 | chan-03 | board-k32pci-pci-78-gsm3 | SIM900 | enabled  | SIMCOM_SIM900 | Revision:1137B08SIM900M64_ST_DTMF_JD_MMS | 861785003839341 |
| 4 | chan-04 | board-k32pci-pci-78-gsm4 | SIM900 | enabled  | SIMCOM_SIM900 | Revision:1137B08SIM900M64_ST_DTMF_JD_MMS | 861785003834706 |
| 5 | chan-05 | board-k32pci-pci-78-gsm5 | SIM900 | enabled  | SIMCOM_SIM900 | Revision:1137B08SIM900M64_ST_DTMF_JD_MMS | 861785003863184 |
| 6 | chan-06 | board-k32pci-pci-78-gsm6 | SIM900 | enabled  | SIMCOM_SIM900 | Revision:1137B08SIM900M64_ST_DTMF_JD_MMS | 861785003826009 |
| 7 | chan-07 | board-k32pci-pci-78-gsm7 | SIM900 | enabled  | SIMCOM_SIM900 | Revision:1137B08SIM900M64_ST_DTMF_JD_MMS | 861785003831553 |
 Total 8 GSM channels
```

```
gsm call stat out - display statistic of call's
 Outgoing GSM call statistic from begin to 2012-10-26 10:36:42
 GSM channels:
| # | Channel | Total | Answered | Duration | ACD | ASR |
| 0 | chan-00 | 0     | 0        | 0        | 0   | 0%  |
| 1 | chan-01 | 0     | 0        | 0        | 0   | 0%  |
| 2 | chan-02 | 37    | 23       | 861      | 37  | 62% | 
| 3 | chan-03 | 35    | 19       | 1697     | 89  | 54% | 
| 4 | chan-04 | 31    | 22       | 812      | 36  | 70% |
| 5 | chan-05 | 32    | 19       | 1064     | 56  | 59% |
| 6 | chan-06 | 30    | 12       | 362      | 30  | 40% |
| 7 | chan-07 | 30    | 20       | 1122     | 56  | 66% |
 Total 8 GSM channels
```

```
modinfo - display version of polygator module
 Polygator module Info:
 -- module version: 1.0.3
 -- asterisk version: 10.9.0
 -- started: Fri Oct 26 09:45:30 2012
 -- uptime: 000:00:52:25 (3145 sec)
```

```
netinfo - display NETWORK information
 GSM channels:
| # | Alias   | Status   | SIM      | Registered | Operator | Code  | IMSI            | RSSI | BER  |
| 0 | chan-00 | disabled |          |            |          |       |                 |      |      |
| 1 | chan-01 | disabled |          |            |          |       |                 |      |      |
| 2 | chan-02 | enabled  | inserted | home net   | MTS UKR  | 25501 | 255017840995341 |  -83 | 0.14 |
| 3 | chan-03 | enabled  | inserted | home net   | MTS UKR  | 25501 | 255017840995176 |  -79 | 0.14 |  
| 4 | chan-04 | enabled  | inserted | home net   | MTS UKR  | 25501 | 255014410530947 |  -79 | 0.14 | 
| 5 | chan-05 | enabled  | inserted | home net   | MTS UKR  | 25501 | 255017840353169 |  -79 | 0.14 |
| 6 | chan-06 | enabled  | inserted | home net   | MTS UKR  | 25501 | 255013070862645 |  -75 | 0.14 |
| 7 | chan-07 | enabled  | inserted | home net   | MTS UKR  | 25501 | 255013070862612 |  -83 | 0.14 |
 Total 8 GSM channels
```

```
trunks - display TRUNK's information
 GSM trunk:
| # | Trunk | Channel | Status  | SIM      | Registered | Operator | Code  |
| 0 | mts   |         |         |          |            |          |       |
|   |       | chan-02 | enabled | inserted | home net   | MTS UKR  | 25501 |
|   |       | chan-03 | enabled | inserted | home net   | MTS UKR  | 25501 |
|   |       | chan-04 | enabled | inserted | home net   | MTS UKR  | 25501 |
|   |       | chan-05 | enabled | inserted | home net   | MTS UKR  | 25501 |
|   |       | chan-06 | enabled | inserted | home net   | MTS UKR  | 25501 |
|   |       | chan-07 | enabled | inserted | home net   | MTS UKR  | 25501 |
 Total 1 GSM trunk
```

```
vinetic - display information about each vinetic (each Vinetic service 4 GSM channel's)
VINETIC "board-k32pci-pci-78-vin0"
 -- device = /dev/polygator/board-k32pci-pci-78-vin0
 -- EDSP firmware version 0.15.56
```

*   trunk gsm

```
create
delete
rename
```

## Making first call

## Troubleshooting
