The WPA configuration for the Wi-Fi backhaul link (in client mode) is configured in `/etc/wpa_supplicant/wpa_supplicant.conf`. In the installation files, an example configuration is provided for WPA2 encryption in which only the SSID and password has to be entered. Most hotel Wi-Fis are not encrypted at all. In this case, replace the network information in `wpa_supplicant.conf` with the following configuration:

```
network={
        ssid="PUT-SSID_HERE"
        key_mgmt=NONE`
}
```
Other examples can be found [here.](http://www.lsi.upc.edu/lclsi/Manuales/wireless/files/wpa_supplicant.conf)