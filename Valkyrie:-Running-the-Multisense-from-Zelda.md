This page documents the necessary changes to run the Multisense driver on Zelda.

## Hardware Modifications

1. Unplug the Ethernet cable coming from the Multisense from the on-robot switch and plug it directly into the second NIC on Zelda (that's the computer under the robot's left arm)

## Software Modifications

1. Use the ROS Multisense driver to set the IP and Gateway of the Multisense back to factory settings (10.66.171.21, 10.66.171.1)
1. Modify zelda's ``/etc/network/interfaces`` to read as follows:
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).
# interfaces(5) file used by ifup(8) and ifdown(8)

# The loopback network interface
auto lo
iface lo inet loopback

# Robot Network
auto em1
iface em1 inet static
    address     10.185.0.41
    subnet      255.255.255.0
    gateway     10.185.0.1
    dns-nameservers 129.215.33.247 129.215.91.244
    #dns-nameservers    139.169.16.150 139.169.31.2 8.8.8.8

# Second connection. Currently unused.
# auto p2p1
# iface p2p1 inet dhcp

# Added by Edinburgh:
auto p2p1
iface p2p1 inet static
        post-up route add -net 239.255.76.0 netmask 255.255.255.0 dev em1
        pre-down route del -net 239.255.76.0 netmask 255.255.255.0 dev em1
        address         10.66.171.20
        netmask         255.255.255.0
        gateway         10.66.171.1
        broadcast       10.66.171.255
        network         10.66.171.0
        mtu             7200
```

This will configure the second NIC to be able to connect directly to the Multisense using MTU = 7200 for full-rate communication. The post-up and pre-down route modifications allow us to send all LCM traffic on the first NIC. After these modifications, please reboot.

1. Install the [valkyrie-lcm-distro](https://github.com/openhumanoids/valkyrie-lcm-distro) underneath ~/openhumanoids
1. Install the new [multisense-lcm-distro](https://github.com/wxmerkt/multisense-lcm-distro) underneath ~/openhumanoids