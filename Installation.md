For installation use a freshly installed Raspian image on a Raspberry Pi. This project has been successfully tested with Raspian Wheezy build date 2014-06-20.

Before proceeding, update Raspian as follows:

`sudo apt-get update && sudo apt-get upgrade`

Once done copy the following to files to the Raspberry Pi:

* [wifipi.tar](https://github.com/martinsauter/WLAN-VPN-Pi/blob/master/wifipi.tar)
* [Wi-Fi-Pi-install-script.sh](https://github.com/martinsauter/WLAN-VPN-Pi/blob/master/Wi-Fi-Pi-install-script.sh)

Open an ssh shell window to the Raspberry Pi and start installation with the following command: IMPORTANT: Make sure the command is issued on the Raspberry Pi and NOT on the local machine as a lot of network related configuration files are changed. 

`chmod 700 Wi-Fi-Pi-install-script
sudo ./Wi-Fi-Pi-install-script.sh`