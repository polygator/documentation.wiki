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