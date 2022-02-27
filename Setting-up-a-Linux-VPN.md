I used Strongswan

![Block Diagram](https://github.com/birdwes/TDA30_Asterisk_h323/blob/main/assets/BlockDiagram.png)

You might want to look at this too: [Dummy IP binding adapter in Debian](https://serverfault.com/questions/935152/debian-9-dummy-network-adapter-works-on-local-but-not-remote/935647#935647)

* [Configuration examples](https://wiki.strongswan.org/projects/strongswan/wiki/UsableExamples)

You will need to generate public/private key pairs for each site: [Setting-up a Simple CA Using the strongSwan PKI Tool](https://wiki.strongswan.org/projects/strongswan/wiki/SimpleCA)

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