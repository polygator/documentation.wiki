GSM card Polygator installation on CentOS 7 Asterisk 11

Two main components are required for GSM-card to work with Asterisk:

1. GSM-card hardware driver - polygator-linux
2. GSM-card Asterisk module (Asterisk channel driver) - chan-polygator

You can install polygator-linux and Asterisk in any order. Check if installation was successfull for each one.

Before getting to installation of __chan-polygator__ you need to have successfully installed:
- polygator-linux
- Asterisk (version <= 11)