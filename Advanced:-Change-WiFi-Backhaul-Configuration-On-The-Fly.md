When it is necessary to change the WiFi backhaul configuration one can edit `/etc/wpa_supplicant/wpa_supplicant.conf` and then reboot the Pi. A quicker way of getting the new configuration up and running without rebooting is to 'down' and 'up' the Wi-Fi backhaul interface as follows after editing `wpa_supplicant.conf`:

```
sudo ifdown wlan1
sudo ifup wland1

```