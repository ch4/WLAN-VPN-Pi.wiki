**Raspberry Pi 3: **

For installation use an up to date Raspbian Jessie image, preferably the "Lite" version as the graphical user interface is not needed.

***

**Raspberry 1/2 ONLY:**

For installation use the following Raspian image on a Raspberry Pi:

http://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2016-03-18/

Newer images break the Access Point functionality for a so far unknown reason. Therefore make sure you only use this version and DO NOT use rpi-update to get a newer kernel as this will break things again. 


***


To keep things simple at this point, the OpenVPN credentials are not yet installed. This will be done in a subsequent step.

Initial step with a new Raspian Image:

Use `sudo raspi-config` to expand the file system, to set timezone options, etc.

Reboot

(Note: no update/upgrade of the packages necessary afterward, will be done by the script below)

Once done copy the following to files to the Raspberry Pi:

* [wifipi.tar](https://github.com/martinsauter/WLAN-VPN-Pi/raw/master/wifipi.tar)
* [Wi-Fi-Pi-install-script.sh](https://raw.githubusercontent.com/martinsauter/WLAN-VPN-Pi/master/Wi-Fi-Pi-install-script.sh)

Open an ssh shell window to the Raspberry Pi and start installation with the following commands: 

**IMPORTANT**: Make sure the command is issued on the Raspberry Pi and NOT on the local machine as a lot of network related configuration files are changed. 

```
chmod 700 Wi-Fi-Pi-install-script.sh
   or
chmod 700 Wi-Fi-Pi-install-script-Pi-3.sh

sudo ./Wi-Fi-Pi-install-script.sh
   or
sudo ./Wi-Fi-Pi-install-script-Pi-3.sh
```

The script will now download all required packages from the Raspberry Pi and Debian repository and copy/paste configuration files in place. In case of the Raspberry Pi 1/2, it will download a pre-compiled binary of the hostapd binary that provides access point functionality as described [here](https://github.com/martinsauter/WLAN-VPN-Pi/wiki).

Once the script is done, it outputs the network configuration of the Wi-Fi access point such as the SSID and the password.

Reboot

**IMPORTANT**: After the reboot it's not possible anymore to ssh into the Raspi via the Ethernet interface for security reasons (as this interface is now backhaul and there should be no SSH access from the backhaul). Therefore you MUST use the Wi-Fi "Pi_AP" to connect!

###Configure Backhaul connectivity

Connectivity to the Internet after reboot is either established over eth0 or wlan1 if a second Wi-Fi USB stick is used. If the Ethernet port is used no additional configuration is needed. If wlan1 is used, it is necessary to configure the Wi-Fi interface as follows:

`sudo nano /etc/wpa_supplication/wpa_supplicant.conf`

In the configuration file, enter the SSID and password for a WPA2 encrypted connection. Other configuration options (e.g. for unencrypted hotel Wi-Fis can be found [here](https://github.com/martinsauter/WLAN-VPN-Pi/wiki/WPA-Configuration).

Once done, disconnect eth0, connect eth0 to the Internet if wlan1 is not used and reboot the Raspberry Pi for the changes to come into effect. 

###Establishing Internet Connectivity

By default, Internet connectivity is established over the OpenVPN tunnel interface. After installation, however, the tunnel interface is not yet in operation as the OpenVPN configuration is not yet complete. As a consequence, Internet connectivity is blocked. Configuring OpenVPN or enabling Internet connectivity without an OpvenVPN tunnel is described on [the next page](https://github.com/martinsauter/WLAN-VPN-Pi/wiki/Start-VPN-or-Direct-Internet-Connection).