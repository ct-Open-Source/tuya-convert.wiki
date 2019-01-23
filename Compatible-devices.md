The following devices are produced by Tuya and successfully flashed with Tasmota:

## Sockets/Multi-sockets

|Vendor|Area|Device Name|Device ID|GPIOs|Notes|2nd MCU|Flash mode/size
|---------|:--------------:|:-----------:|:---------:|:------------:|:-------------------:|:-----------:|:------------:|
|Maxico|EU|Wifi Smart Socket|W-DE004|--|--|N|?|
|BlitzWolf|EU|Smart Socket|BW-SHP2|--|Device profile already included in Tasmota|N|?|
|Joywell|EU|4-Plug-Multi-Socket (Type F)|?|--|clearly Tuya, but c't-sample was destroyed when tested, so no GPIOs yet. Hard to flash via serial due to GPIO 0 being on the back of the module (blocked by relay)|N|DOUT/1MB|

## Battery-powered Sensors

|Vendor|Area|Device Name|Device ID|GPIOs|Notes|2nd MCU|Flash mode/size
|---------|:--------------:|:-----------:|:---------:|:------------:|:-------------------:|:-----------:|:------------:|
|Luminea|EU|WLAN-PIR-Bewegungsmelder|XMD-101.app|--|STM32 as 2nd MCU|Y|?|
