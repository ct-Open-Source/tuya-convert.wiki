Process to flash EPicka smart plugs  ( https://www.amazon.com/EPICKA-Mini-Wireless-Compatible-Assistant-Required/dp/B07BW9QB1G )

I used a Pi Zero W to flash. Here are high level steps..

* install raspian lite
* setup USB Gadget mode (unless you have keyboard/monitor). It might give you self assigned IP instead of regular network IP. That's okay. You can still ssh to pi.
* You will have to kill wpa_supplicant otherwise wifi hotspot will not start. Since you are connected using usb-gadget mode, your ssh session will still work.
* follow main tuya-convert steps.
* make sure to flash with user2 mode otherwise you will brick your smart plugs.