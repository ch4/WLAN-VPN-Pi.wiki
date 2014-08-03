To automatically start the VPN tunnel at the end of the boot process add the following line to `/etc/rc.local` before `exit 0`:

```
#start the tunnel interface
sudo /home/pi/start-vpn.sh

```