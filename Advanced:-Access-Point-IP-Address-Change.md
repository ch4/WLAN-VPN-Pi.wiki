In some cases it might be required to change the IP address range used by the Wi-Fi access point network (which is 192.168.55.0 by default). This is for example necessary if the backhaul network (Wi-Fi or Ethernet) uses the same subnet. To change the Access Point's IP address range, **three** configuration files need to be modified. The following example shows how these files look like when the network is changed to 10.250.250.0, with the Access Point becoming 10.250.250.1.

```
### /etc/network/interfaces

auto wlan0
iface wlan0 inet static
address 10.250.250.1
netmask 255.255.255.0
network 10.250.250.0
broadcast 10.250.250.255


### /etc/dhcp/dhcpd.conf

subnet 10.250.250.0 netmask 255.255.255.0 {
range 10.250.250.10 10.250.250.150;
option broadcast-address 10.250.250.255;
option routers 10.250.250.1;
default-lease-time 600;
max-lease-time 7200;
option domain-name "local";
option domain-name-servers 10.250.250.1;

### /etc/ssh/sshd_config

# What ports, IPs and protocols we listen for
Port 22
# Use these options to restrict which interfaces/protocols sshd will bind to
#ListenAddress ::
ListenAddress 10.250.250.1
}

```