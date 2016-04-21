After booting, connectivity to the Internet over the Wi-Fi access point (wlan0 interface) via Ethernet (eth0) or a second Wi-Fi USB stick (wlan1 interface) is blocked for security reasons if the VPN tunnel can't be brought up (which would be the case if the VPN is not configured or a hotel landing page that has to be confirmed first prevents the tunnel establishment.

###Direct Internet Connection
For a first test or to interact with a hotel landing page, try a direct Internet connection without the VPN tunnel first. SSH to the Raspberry Pi and issue the following command:

`sudo ./stop-vpn-common.sh`

This 'stop' command removes a VPN tunnel if it exists and activates a direct NATing. A number of warning/error messages might be shown when the command is executed if the VPN tunnel did not exist. These can be ignored.

###Starting the VPN tunnel

The VPN tunnel can be started either directly after booting while no Internet connectivity is bridged to wlan0 or after issuing the stop command discussed above. The later might be necessary in a hotel scenario where the hotel requires a guest to log-in to their Wi-Fi first before Internet access is granted. 

The VPN tunnel establishment requires a number of VPN configuration files that have to be obtained from the VPN Service provider: 

`ca.crt`

`raspi-client.3des.key`

`raspi-client.crt`

Optional (see below):

`ta.key`

`pwd.txt`


These have to be copied to `/etc/openvpn`. Afterward, they have to be made read/write only to root:

`sudo chmod 600 /etc/openvpn/*`

The OpenVPN client of this project has been pre-configured for the VPN server configuration described in [this post](http://readwrite.com/2014/04/10/raspberry-pi-vpn-tutorial-server-secure-web-browsing). Public VPN servers might use different encryption settings and keys which requires changes to the local OpenVPN client configuration file.

The first three files are used by all VPN service providers. The filenames might be different, so either adapt them or change the `/etc/openvpn/client.conf` configuration file accordingly. 

If the VPN service provider does not issue a `ta.key` file, remove it from the `client.conf` configuration file. 

Some VPN service providers password protect the client key. If this is the case, put the password in `pwd.txt` so the OpenVPN client daemon can read it automatically.

Once all of these things are in place, the OpenVPN client can be started as follows:

`sudo ./start-vpn.sh`

After a few seconds, `ifconfig` should show the tunnel interface `tun0`. Details of the tunnel establishment can be queried via `cat /var/log/syslog`.
