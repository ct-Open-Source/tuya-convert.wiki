The following devices are produced by Tuya and can be flashed with third-party firmware. It is recommended that you make a backup of the factory firmware in the event that you need to revert to it should the third-party firmware not function properly with your device.

Since [Sonoff-Tasmota](https://github.com/arendst/Sonoff-Tasmota) version 6.4.1.16, the firmware supports [templates](https://github.com/arendst/Sonoff-Tasmota/wiki/Templates)  for configuring unsupported devices. With version 6.4.1.17 templates are easily configurable in the web UI. It is recommended to use templates instead of changing `Generic Module (18)` GPIO assignments. The [Tasmota wiki](https://github.com/arendst/Sonoff-Tasmota/wiki) has started maintaining a list of [user created templates](https://blakadder.github.io/templates/). There are numerous devices based on Tuya Wi-Fi modules. It may not be possible for all of them to work as expected with Tasmota. If you have a new device that does not have an existing module/template, you may refer to this [guide](https://github.com/arendst/Sonoff-Tasmota/wiki/Configuration-Procedure-for-New-Devices) to configure the device.

## Sockets/Multi-sockets

|Success?|Vendor|Area|Device Name|GPIOs|Notes|
|--------|------|----|-----------|-----|-----|
|Yes|Teckin|EU|SP22||Without screws to open|
|Yes|Teckin|UK|SP23-2-D|||
|Yes|Gosund|EU|SP1|||
|Yes|CE (Costco)|CA|Wifi power bar LTS-6A-W5|0: LED1i, 14: Relay1 (Left), 12: Relay2, 13: Relay3, 4: Relay4, 5: Relay5, 16: Button1i||
|Yes|Medion|AU|Smart Plug S85225|3:Button1, 4:BL0937CF, 5:HLWBLCF1, 12:HLWBL SELi, 13: Led1i, 14: Relay1|-----|
|Yes|AVATTO|EU|JH-G01E|1:CSE7766Tx, 3:CSE7766Rx, 12:Button1, 13:Led1i, 14:Relay1||
|Yes|BlitzWolf|CN|BW-SHP5|||
|Yes|BlitzWolf|CN|BW-SHP6|||


## Lights

|Success?|Vendor|Area|Device Name|GPIOs|Notes|
|--------|------|----|-----------|-----|-----|
|Yes|Teckin|UK|SB50|255,255,255,255,37,255,255,255,38,40,39,255,255||
|Yes|Bneta|ZA|A60|255,255,255,255,140,37,0,0,38,142,141,255,255||
|Yes|Feit|US|BPA800/RGBW/AG/2(P)|255,255,255,255,37,38,255,255,141,142,140,255,255|Used tuya-convert development branch from commit 69ea7d3d2604e00c195c615223085bba3dd605f4.<br/>https://github.com/arendst/Sonoff-Tasmota/issues/6534#issuecomment-538788860|
|Yes|Generic|EU|ebay RGBCW GU10|0,255,0,255,40,0,0,0,38,39,37,0,0|LEDs turn on full brightness when no PWM signal is given (power on), see [ebay link](https://www.ebay.com/itm/GU10-Wifi-Smart-LED-Light-Bulb-For-Amazon-Alexa-Google-Home-Remote-Control-F3d/254298981417)|
|Yes|LSC|EU|Filament E14|0,255,0,255,0,0,0,0,38,0,37,0,0||
|Yes|LSC|EU|Filament M E27|0,255,0,255,0,0,0,0,38,0,37,0,0||
|Yes|LSC|EU|Filament L E27|0,255,0,255,0,0,0,0,38,0,37,0,0||
|Yes|LSC|EU|Filament XL E27|0,255,0,255,0,0,0,0,38,0,37,0,0||
|Yes|LSC|EU|Filament XXL E27|0,255,0,255,0,0,0,0,38,0,37,0,0||
|Yes|LSC|EU|RGBW E14|0,255,0,255,0,0,0,0,181,0,180,0,0|See [#6495](https://github.com/arendst/Sonoff-Tasmota/issues/6495)||
|Yes|LSC|EU|RGBW GU10|0,255,0,255,0,0,0,0,181,0,180,0,0|See [#6495](https://github.com/arendst/Sonoff-Tasmota/issues/6495)||
|No|LSC|EU|RGBW E27|n/a|Contains RTL8710BN||


## LED Strips

|Success?|Vendor|Area|Device Name|GPIOs|Notes|
|--------|------|----|-----------|-----|-----|
|Yes|LSC|EU|970750|51,255,255,255,37,255,255,255,38,40,39,255,255|IR Rules: https://www.mikrocontroller.net/attachment/430330/rules.text
## Switches/Dimmers

|Success?|Vendor|Area|Device Name|GPIOs|Notes|
|--------|------|----|-----------|-----|-----|

## Miscellaneous

|Success?|Vendor|Area|Device Name|GPIOs|Notes|
|--------|------|----|-----------|-----|-----|
