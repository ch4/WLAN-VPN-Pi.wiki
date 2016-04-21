When a VPN tunnel is established it has to be ensured that all DNS requests are sent through the VPN tunnel and are not leaking to a DNS server that can be reached locally outside the tunnel (e.g. the hotel's DNS server). Over the different versions of the software this has been done in different ways. Starting with V1.5, the implementation is as follows:

**VPN Tunnel Establishment**: The DNSMasq configuration file is changed (`/etc/dnsmasq.conf.with-tunnel`). All DNS requests are then sent to 8.8.8.8 (Google DNS) that is reachable over the VPN tunnel that provides the default gateway.

**VPN Tunnel Tear Down**: The DNSMasq configuration file is changed (`/etc/dnsmasq.conf.no-tunnel`). DNSMasq then uses the DNS servers provided by Resolvconf.

For details see [this blog post](https://blog.wirelessmoves.com/2016/04/dns-decisions-resolvconf-dnsmasq-and-how-they-play-together.html).