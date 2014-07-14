After booting, connectivity to the Internet over the Wi-Fi access point (wlan0 interface) via Ethernet (eth0) or a second Wi-Fi USB stick (wlan1 interface) is blocked for security reasons. It can be started as follows:

###Direct Internet Connection
For a first test, try a direct Internet connection without the VPN tunnel first. SSH to the Raspberry Pi and issue the following command:

`sudo ./stop-vpn-common.sh`

This 'stop' command removes a VPN tunnel if it exists and activates a direct NATing. A number of warning/error messages might be shown when the command is executed if the VPN tunnel did not exist. These can be ignored.

###Starting the VPN tunnel

The VPN tunnel can be started either directly after booting while no Internet connectivity is bridged to wlan0 or after issuing the stop command discussed above. The later might be necessary in a hotel scenario where the hotel requires a guest to log-in to their Wi-Fi first before Internet access is granted. 

The VPN tunnel establishment requires the following VPN configuration files that have to be obtained from the VPN Service provider:

`ca.crt`

`raspi-client.3des.key`

`raspi-client.crt`

Optional (see below):

`ta.key`

`pwd.txt`

The first three files will be used by all VPN Service providers. The filenames might be different, so either adapt them or change the `/etc/openvpn/client.conf` configuraiton file accordingly. 

If the VPN service provider does not issue a `ta.key` file, remove it from the `client.conf` configuration file. 

Some VPN service providers password protect the client key. If this is the case, put the password in `pwd.txt` so the OpenVPN client deamon can read it automatically.