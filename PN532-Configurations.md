Working PN532 configurations for "the red one" (Elechouse pn532 v3):

1. Raspberry Pi
- I2C: 5V/GND/SDA/SCL <--> [Raspberry Pi GPIO layout](https://pinout.xyz/#)
- Credits with modifications to: https://noopz.github.io/mifareclasscracking/

2. Arduino as TTL
- Unable to get working, however, with #3 working maybe this can be revisited

3. *HSU*
- USB to TTL device
- 5V <--> 5V / GND <--> GND
- TX <--> RX
- sudo nano /etc/nfc/libnfc.conf --> set name to anything and connstring to "pn532_uart:/dev/ttyUSB0" (or whatever dev port found with `dmesg` command)
- *sudo* nfc-list or miLazyCracker (non-sudo will not work)