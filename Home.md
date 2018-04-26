# Troubleshoot TUN 

To check if your container has been allocated TUN permissions appropriately, simply run:

`    # cat /dev/net/tun`

This should be returned:

`    # cat: /dev/net/tun: File descriptor in bad state`

If you get a 'Permission Denied' error or anything else, there is likely a problem with the TUN configuration for your container/vps.

`ip ad sh tun0`

# Troubleshoot Tinc

If tinc starts without problems, but if the VPN doesn’t work, you will have to find the cause of the problem. The first thing to do is to start tinc with a high debug level in the foreground, so you can directly see everything tinc logs:

`tincd -n netname -d5 -D`

If tinc does not log any error messages, then you might want to check the following things:

*    tinc-up script Does this script contain the right commands? Normally you must give the interface the address of this host on the VPN, and the netmask must be big enough so that the entire VPN is covered.
*     Subnet Does the Subnet (or Subnets) in the host configuration file of this host match the portion of the VPN that belongs to this host?
*     Firewalls and NATs Do you have a firewall or a NAT device (a masquerading firewall or perhaps an ADSL router that performs masquerading)? If so, check that it allows TCP and UDP traffic on port 655. If it masquerades and the host running tinc is behind it, make sure that it forwards TCP and UDP traffic to port 655 to the host running tinc. You can add ‘TCPOnly = yes’ to your host config file to force tinc to only use a single TCP connection, this works through most firewalls and NATs. Since version 1.0.10, tinc will automatically fall back to TCP if direct communication via UDP is not possible.

## Error messages
### Bogus data received

`Jan 1 12:00:00 host tinc.net[1234]: Bogus data received from node (192.0.43.10)`

Tinc tries to connect to another node but reports that bogus data has been received. This problem is almost always caused by a problem with the RSA keys from one of the nodes. Check that there is only one key in each rsa_key.priv and in each host config file. Also make sure that the host config files with the same name contain the same key on both nodes. When in doubt, remove the rsa_key.priv files, remove the public keys from the host config files, generate new keys and distribute them again.
Cannot ping the other node(s)

`PING 192.168.1.1 (192.168.1.1) 56(84) bytes of data.`
`From 192.168.1.1 icmp_seq=1 Destination Net Unknown`

Or when logging with debug level 5:

`Jan 1 12:00:00 host tinc.net[1234]: Cannot route packet from node (MYSELF): unknown IPv4 destination address 192.168.1.1`

When trying to ping another node, it can happen that there is no response. First, check that the other node is really online, and that tinc has made a connection with it. When running tinc in router mode (which is the default), check that the node you are trying to reach has a Subnet statement in its host config file that contains the IP address you are trying to reach.
### Packets looping back to us

`Jan 1 12:00:00 host tinc.net[1234]: Packet with destination 192.168.1.1 is looping back to us!`

A packet is received from the tapdevice, and tinc tries to send it to the right destination, but finds out that this packet should be send to itself. Chances are that a “Subnet = …” line in the host configuration file of this tinc daemon is wrong. Change it to a subnet that is accepted locally by another interface, or if that is not the case, try changing the prefix length into /32. 
