For installation use a freshly installed Raspian image on a Raspberry Pi. This project has been successfully tested with Raspian Wheezy build date 2014-06-20. To keep things simple at this point, the OpenVPN credentials are not yet installed. This will be done in a subsequent step.

Before proceeding, update Raspian as follows:

`sudo apt-get update && sudo apt-get upgrade`

Once done copy the following to files to the Raspberry Pi:

* [wifipi.tar](https://github.com/martinsauter/WLAN-VPN-Pi/blob/master/wifipi.tar)
* [Wi-Fi-Pi-install-script.sh](https://github.com/martinsauter/WLAN-VPN-Pi/blob/master/Wi-Fi-Pi-install-script.sh)

Open an ssh shell window to the Raspberry Pi and start installation with the following commands: 

**IMPORTANT**: Make sure the command is issued on the Raspberry Pi and NOT on the local machine as a lot of network related configuration files are changed. 

`chmod 700 Wi-Fi-Pi-install-script`

`sudo ./Wi-Fi-Pi-install-script.sh`

The script will now download all required packages from the Raspberry Pi and Debian repository and copy/paste configuration files in place. Also, it will download a pre-compiled binary of the hostapd binary that provides access point functionality as described [here](https://github.com/martinsauter/WLAN-VPN-Pi/wiki).

Once the script is done, it outputs the network configuration of the Wi-Fi access point such as the SSID and the password. Note these down and then reboot the Raspberry Pi. Disconnect the Ethernet port and use the Wi-Fi access point now provided by the Pi.

Note: By default, Internet connectivity is blocked for security reasons and has to be activated first. How this is done is described on [the next page](https://github.com/martinsauter/WLAN-VPN-Pi/wiki/Start-VPN-or-Direct-Internet-Connection).