Wiregaurd is a VPN that we're using between traveler and mgmt01 through the firewalls.

## Install steps

1. Download wireguard on windows machine via www.wireguard.com/install.
1. Create a new tunnel.
1. First firewall: create new interface for wireguard with the following conf:

![image](https://user-images.githubusercontent.com/70776282/160287948-9104f672-a19d-43a5-a72c-4a9e99265aa3.png)

4. Finish Wiregaurd conf on traveler using the following screenie:

![image](https://user-images.githubusercontent.com/70776282/160288000-c52fd85b-0f15-4901-8f33-f7d7d5910a67.png)

5. Create firewalls on any/all firewalls between the connection which include the following conf:
* VPN-to-LAN: Source address (10.0.99.100 in the example) can initiate a connection to destination.
* LAN-to-VPN: Established connections allowed backwards.
* Assign firewalls to zones following week 4 conf.
