## Generic Install Instructions
Before running Tuya-Convert, **you need to disconnect the Pi from its Wi-Fi network**, enabling the required `vtrust-flash` WiFi network to broadcast correctly. There are multiple ways of doing this: 

**_Warning_** ***You will need to be connected via Ethernet or "USB Gadget mode" to continue use after disabling wifi.***

Option 1. _Via GUI_: connect via VNC viewer, click the Wifi Icon, select your network and disconnect.

Option 2. _Via SSH/Terminal_: paste the command `sudo killall wpa_supplicant`

Option 3. _Via SSH/Terminal_: 

                       - type sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

                       - Delete the wifi network block including network={}

                       - Close the file (ctrl x, y, enter)

                       - sudo reboot

You can now follow the instructions on the main page.

## Pi Zero W
Setup [USB Serial Gadget mode](https://github.com/ct-Open-Source/tuya-convert/wiki/Using-Only-a-Stock-Raspberry-Pi-ZeroW-and-USB-Cable) (unless you have keyboard/monitor)