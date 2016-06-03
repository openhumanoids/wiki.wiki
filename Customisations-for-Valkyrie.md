The following are customisations of the link, zelda and vis machines ontop of Ubuntu 14.04 installation

### Changes during Installation

to install nasa_val_system_config_vis04 network settings needed to be changed:
- filled in the hosts lists with link/zelda/ABCD ips
- remove ROS_IPs from bashrc files and set from NASA scripts

Getting NASA code:
- download python-pyqtgraph_########.deb , nasa-val-system-vis.deb
- from valkyrie wiki, get valkyrie code, download packages first
- (eventually install from deb build server0)

disable NM from using eth0 (with its mac address) in /etc/NetworkManager/NetworkManager.conf
* [keyfile]
* unmanaged-devices=mac:<mac-address-here>

install python package

install nasa-val-.....

/etc/network/interfaces should contain references to:
* iface eth0 inet static
* this manually sets up the eth0 interface without using NetworkManager

this also required using edinburgh specific dns gateways 
- default (129.215.91.250) was not used
- dns server settings for edinburgh used instead

insert into bash:
- A few helpers for using git
- bash_nasa_val which sets NASA's setup.
- ROS_PACKAGE_PATH is set from this
- TODO: to source edinburgh stuff:
- append an 03_edinburgh into ~/.bash_nasa_val.d

####SSH Login without password
http://www.linuxproblem.org/art_9.html

First log in on A as user a and generate a pair of authentication keys. Do not enter a passphrase:

````
a@A:~> ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/a/.ssh/id_rsa): 
Created directory '/home/a/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/a/.ssh/id_rsa.
Your public key has been saved in /home/a/.ssh/id_rsa.pub.
The key fingerprint is:
3e:4f:05:79:3a:9f:96:7c:3b:ad:e9:58:37:bc:37:e4 a@A
```

Now use ssh to create a directory ~/.ssh as user b on B. (The directory may already exist, which is fine):

```
a@A:~> ssh b@B mkdir -p .ssh
b@B's password: 
```

Finally append a's new public key to b@B:.ssh/authorized_keys and enter b's password one last time:

```
a@A:~> cat .ssh/id_rsa.pub | ssh b@B 'cat >> .ssh/authorized_keys'
b@B's password: 
```

From now on you can log into B as b from A as a without password:

```
a@A:~> ssh b@B
```

#### SSH alisaes
Add contents like this to .ssh/config
```
Host link
        User val
        HostName 10.185.0.40

Host zelda
        User val
        HostName 10.185.0.41
```


### Management of eth0 interface
Add this contents to /etc/network/interfaces

```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).
# interfaces(5) file used by ifup(8) and ifdown(8)

# The loopback network interface
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
        address 10.185.0.104
        netmask 255.255.255.0
        gateway 10.185.0.1
        dns-nameservers 129.215.33.247 129.215.91.244
```

#### Modification to number of user watches to resolve the following (unexplained) issue

Note the "No space left on device":

```
edbot@vis04:~ $ ui_builder 
2016-04-05 11:57:26 ui_builder     : [INFO    ] ui_builder called with unknown args:
2016-04-05 11:57:26 ui_builder     : [INFO    ] Style: Cleanlooks
2016-04-05 11:57:26 ui_builder     : [INFO    ] setting style to: Cleanlooks
2016-04-05 11:57:26 ui_builder     : [INFO    ] ui_file: None
2016-04-05 11:57:26 ui_builder     : [INFO    ] parameterDicts: []
addFile:/var/log/nasa_common_logging.log
QInotifyFileSystemWatcherEngine::addPaths: inotify_add_watch failed: No space left on device
QFileSystemWatcher: failed to add paths: /var/log/nasa_common_logging.log
2016-04-05 11:57:26 ui_builder     : [INFO    ] Main window init: None
```

Make this command:
```
echo 524288 | sudo tee -a /proc/sys/fs/inotify/max_user_watches
```

### Content of Zelda etc network interfaces file to directly connect Multisense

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
	address		10.185.0.41
	subnet		255.255.255.0
	gateway		10.185.0.1
	dns-nameservers 129.215.33.247 129.215.91.244
	#dns-nameservers	139.169.16.150 139.169.31.2 8.8.8.8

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
Ros utility to change the IP of the multisense on the robot:
```
rosrun multisense_lib ChangeIpUtility -a 10.185.0.42 -A 10.66.171.42 -G 10.66.171.1 -N 255.255.255.0
```

### Commands to change IP addresses of Multisense (May 2016)

This was carried out on the gondalin desktop with the Valkyrie multisense.

* rosrun multisense_lib ChangeIpUtility -a 10.185.0.42 -A 10.66.171.42 -G 10.66.171.1 -N 255.255.255.0
* NEW address: 10.66.171.42
* NEW gateway: 10.66.171.1
* NEW netmask: 255.255.255.0
* directly after that we could ping 10.185.0.42. Rebooted and switched desktop to 10.66.171.XX and could ping the robot multisense at 10.66.171.42
