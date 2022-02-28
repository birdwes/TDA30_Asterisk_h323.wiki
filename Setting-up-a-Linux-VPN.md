I used Strongswan

![Block Diagram](https://github.com/birdwes/TDA30_Asterisk_h323/blob/main/assets/BlockDiagram.png)

You might want to look at this too: [Dummy IP binding adapter in Debian](https://serverfault.com/questions/935152/debian-9-dummy-network-adapter-works-on-local-but-not-remote/935647#935647)

* [Configuration examples](https://wiki.strongswan.org/projects/strongswan/wiki/UsableExamples)

## Keys

You will need to generate public/private key pairs for each site: [Setting-up a Simple CA Using the strongSwan PKI Tool](https://wiki.strongswan.org/projects/strongswan/wiki/SimpleCA)

## ipsec.conf

My public server `ipsec.conf` file

```
config setup

conn %default
        fragmentation=yes
        dpdaction=restart
        ikelifetime=60m
        keylife=20m
        rekeymargin=3m
        keyingtries=%forever
        keyexchange=ikev2
        mobike=no

conn net-net-ca-cert
      leftsubnet=100.126.2.0/24
      leftcert=public_server.pem
      right=<site 1 IP address>
      rightsubnet=100.126.1.0/24
      rightid="CN=site1.example.com"
      auto=route

```

Site 1 config file

```

config setup
        charondebug="all"

conn %default
        fragmentation=yes
        dpdaction=restart
        ikelifetime=60m
        keylife=20m
        rekeymargin=3m
        keyingtries=%forever
        keyexchange=ikev2
        mobike=no

conn net-net-ca-cert
      left=%any
      leftsubnet=100.126.1.0/24
      leftcert=site1.pem
      right=<public server IP address>
      rightsubnet=100.126.2.0/24
      rightid="CN=public_server"
      auto=route

```

## rc.local

I added this to `/etc/rc.local` on the Site 1 server (Raspberry Pi):

```
# Create virtual LAN adapter
#

ip tuntap add name tun0 mode tun
ip link set dev tun0 up
ip address add 100.126.1.1/25 dev tun0
ip address add 100.126.1.129/25 dev eth0:1
route add -net 100.126.2.0/24 gw 100.126.1.1

ipsec restart
```

This, on the publicly hosted server:

```
ip tuntap add name tun0 mode tun
ip link set dev tun0 up
ip address add 100.126.2.1/32 dev tun0
route add -net 100.126.1.0/24 gw 100.126.2.1

ipsec restart
```

The Raspberry Pi has only one ethernet adapter, so the above creates a second subnet on the same LAN segment, which is not routable to the internet at large.

Note that the public server has no bindings at all, to eth0.  It too, has only one ethernet adapter, which is public to the world.

## IPGW4 IP Settings

IPGW4 - 3480 card IP configuration at Site 1:

1.1.1 IP Address Settings
|Settings||
|----|----|
|	IP Address	|100.126.1.200|
|	Subnet Mask	|255.255.255.0|
|	Default Gateway	|100.126.1.1|

## Asterisk IP Settings

The above IP addresses correspond to this in the Asterisk config file `/etc/asterisk/ooh323.conf` on the publicly hosted server.

```
[general]
port = 1720
bindaddr = 100.126.2.1

[TDA30_2]
type=user
host=100.126.1.200
context=sip
h245Tunneling=no

[TDA30_2_out]
type=peer
host=100.126.1.200
context=sip
h245Tunneling=no
```

## NAT routers

If your Site 1 LAN is behind a NAT router, you will need to configure your router for ports 500 and 4500.  See [NAT Traversal (NAT-T)](https://wiki.strongswan.org/projects/strongswan/wiki/NATTraversal) .