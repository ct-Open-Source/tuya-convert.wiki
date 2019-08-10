Installing via a Raspberry Pi requires you to disconnect from the current Wifi Network.
If you do not, the _**vtrust-flash**_ WiFi network does not broadcast as required.

To make the Pi forget your network via terminal (or SSH):
1. Type `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

2. Delete the wifi network block **including network={}**

`network={`

        `ssid="MiMesh_31DC_CE23"`

        `psk="2Zambia3"`

`}`

3. Save changes (ctrl-x > y > enter)

4. Reboot `sudo reboot`