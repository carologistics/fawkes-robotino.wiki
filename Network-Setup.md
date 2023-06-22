## General

The Linksys is getting connected to the WAN.
Optionally, hook the Linksys to a switch.
The Ubiquiti LR is connected to the Linksys/switch.
The refbox AP is also connected to the Linksys/switch.

## Linksys

Current IP: 172.26.108.1
user/pw: root/root

In case of reset: set LAN to static and set IP to above mentioned current IP.  

## Ubiquiti LR

Current IP: 172.26.108.2

The AP is managed via a unifi console, currently running on the central agent through Docker.
Navigate to ~/unifi und run `podman-compose up` to run it.

user/pw: robotino/dieirrenivans

More information on the docker image is found here: https://hub.docker.com/r/linuxserver/unifi-controller

In order to manage the AP through a different console, run the docker-container, go to https://localhost:8443 and login.
The console will not properly adopt the AP automatically, unless you have the same database as the original controller.

In that case you can hard-reset the AP and start the adoption again. 
This requires to turn on the DHCP server on the Linksys, such that the Ubiquiti AP gets an IP address.
It should show up in the console, but get stuck on the adoption step. 
To resolve this, ssh onto the Ubiquiti LR using ubnt@<ip-address> and password ubnt. 
Then type 
```
set-inform http://<ip-address-of-console>:8080/inform. 
```
This should resolve the adoption problems.

## Engenius

The Engenius was the predecessor of the Ubiquiti LR AP and should not be used anymore.

Current IP: 172.26.108.2

user/pw: admin/dieirrenivans

In Case of reset: set default gateway to Lynksis, and set static ip to the 172.26.108.2 and netmask: 255.255.255.0.

## TP Link

I'd sure like to know.

