We are using chrony for time synchronisation.

```
sudo apt-get install chrony
```

Here are the config files that need to be put here: ``/etc/chrony/chrony.conf``

For the master (robot workstation/vis):

```
# master
keyfile /etc/chrony/chrony.keys
commandkey 1
# X.Y.Z.0 is your local subnet
cmdallow 10.185.0.0/24
pidfile /var/run/chrony-internal.pid
# external timeserver ip - using Edinburgh Uni Network Time Service
server 129.215.205.191 minpoll 3 maxpoll 15 offline
# initstepslew 0 forces any time difference to be 'step'ed correct instead of 'slew'ed correct
initstepslew 0 129.215.205.191  # Edinburgh Uni Network Time Server
driftfile /var/lib/chrony/chrony.drift
log tracking measurements statistics
logdir /var/log/chrony
maxupdateskew 100.0
dumponexit
dumpdir /var/lib/chrony
local stratum 10
allow 10/8
allow 192.168/16
allow 172.16/12
# same X and Y as above
allow 10.185
logchange 0.5
rtconutc
```


For the robot (zelda and link):

```
# not master
keyfile /etc/chrony/chrony.keys
commandkey 1
# X.Y.Z.0 is your local subnet
cmdallow 10.185.0.0/24
# master's ip
server 10.185.0.104 minpoll 0 maxpoll 5 offline
# initstepslew 0 forces any time difference to be 'step'ed correct instead of 'slew'ed correct
initstepslew 0 10.185.0.104
makestep 0.005 -1
driftfile /var/lib/chrony/chrony.drift
log tracking measurements statistics
logdir /var/log/chrony
maxupdateskew 100.0
dumponexit
dumpdir /var/lib/chrony
local stratum 10
allow 10/8
allow 192.168/16
allow 172.16/12
# same X and Y as above
allow 10.185
logchange 0.5
rtconutc
```



For the secondary operator computer (gondolin):

```
# not master
keyfile /etc/chrony/chrony.keys
commandkey 1
# X.Y.Z.0 is your local subnet
cmdallow 10.185.1.0/24
# master's ip
server 10.185.0.104 minpoll 0 maxpoll 5 offline
# initstepslew 0 forces any time difference to be 'step'ed correct instead of 'slew'ed correct
initstepslew 0 10.185.1.104
makestep 0.005 -1
driftfile /var/lib/chrony/chrony.drift
log tracking measurements statistics
logdir /var/log/chrony
maxupdateskew 100.0
dumponexit
dumpdir /var/lib/chrony
local stratum 10
allow 10/8
allow 192.168/16
allow 172.16/12
# same X and Y as above
allow 10.185
logchange 0.5
rtconutc
```


Chrony can be restarted after changing the config files via ``sudo /etc/init.d/chrony restart``

Note, we are using the University of Edinburgh time servers here (129.*)