If a device in the Wi-Fi network of the Raspberry Pi provides a service to the Internet over the OpenVPN tunnel, NAT forwarding through the NAT masquerading on the Raspberry Pi is required. This can be configured as follows:

###Configure NAT forwarding in the start-vpn.sh script

Add the following statements at the end of the script to forward TCP port 7439 through the NAT to the device with IP address 192.168.55.9: 

```
# Configure forwarding for services running on devices behind the nat
# Note: It's a good idea to configure a fixed ip address for the device in /etc/dhcp/dhcpd.conf
#
sudo iptables -A PREROUTING -t nat -i tun0 -p tcp --dport 7439 -j DNAT --to 192.168.55.9:7439
sudo iptables -A FORWARD -p tcp -d 192.168.55.9 --dport 7439 -j ACCEPT
```

###Configure fixed IP address for device running the service

To make sure that the device on which the service is running always given the same IP address, bind it's Ethernet address to a fixed IP address by adding the following configuration at the end of '/etc/dhcp/dhcpd.conf':

```
host DEVICE-NAME {
  hardware ethernet 42:46:dd:51:22:39;
  fixed-address 192.168.55.9;
}
```

Note: It's likely that there's also additional configuration required in the subnet before the OpenVPN server. How this is done depends on the setup there and is thus outside the scope of this document.