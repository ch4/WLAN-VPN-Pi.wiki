**Version 1.5: The VPN tunnel is auto-started at the end of the boot process:**

This is done in `/etc/rc.local` with the following line before `exit 0`:

```
#start the tunnel interface
sudo /home/pi/start-vpn.sh

```
To always start WITHOUT a VPN tunnel in place change the line to include `stop-vpn-common.sh`.

___

**Version 1.4: The VPN tunnel is auto-started at the end of the boot process**

___

**Earlier Releases:**

To automatically start the VPN tunnel at the end of the boot process add the following line to `/etc/rc.local` before `exit 0`:

```
#start the tunnel interface
sudo /home/pi/start-vpn.sh

```