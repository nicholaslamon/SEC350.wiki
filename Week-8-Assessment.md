## Assessment Description
For the assessment, you will be given a 3 zone network to configure that consists of:
* **traveler**.  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)
* **edge01**.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)
* **nginx01**.  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)
* **dhcp01**.  A LAN based dhcp server running Ubuntu

### Requirements
1. All systems should have an accurate hostname.
1. All Linux systems should have a named sudo or administrator user.
1. The two new ubuntu systems do not have a firewall enabled, this is ok (for now)
1. wks1, mgmt01 should be able to surf the internet.
1. wks1, mgmt1 should be able to navigate to nginx01
1. mgmt01 should be able to ssh to nginx01
1. nginx01 should be able to ping log01
1. nginx01 and dhcp01 should log auth and auth/priv events and user events to log01/graylog.
1. nginx01 should have a custom web page (practice this on jump)
1. traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
1. nginx01 must log dhcp events to graylog.  This will require research before the assessment.  You did a dhcp server in SYS255.
1. traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.
1. dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
1. WKS1 should use dhcp addressing
1. edge01 should log kernel events (the firewall deny messages to graylog)

## Prelim/Edge01

Follow the lovely doc that Nick has shared with me to get the new edge01 setup and ready to go. Once that is done, go to MGMT and ssh in and copy paste the rest of the config.

## NGINX

Setup the regular stuff (hostname, network access, sudo user) and then follow the following conf.
(Link if needed https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/?_bt=569896972766&_bk=&_bm=&_bn=g&_bg=134035122191&gclid=CjwKCAiAgvKQBhBbEiwAaPQw3BPt-ItYzIM8iPBufbNN1_-UEfMt3hVDbDpSKuM2x5g_459w6nojoRoC2j0QAvD_BwE)

1. `sudo wget http://nginx.org/keys/nginx_signing.key`
1. `sudo apt-key add nginx_signing.key`
1. `cd /etc/apt`
1. `sudo vi sources.list`
1. `deb http://nginx.org/packages/ubuntu focal nginx` <- drop on end of file
1. `deb-src http://nginx.org/packages/ubuntu focal nginx` <- drop on end of file
1. `sudo apt-get update`
1. `sudo apt-get install nginx`
1. `sudo systemctl start nginx.service`
1. Browse to address of server to make sure it works.
1. `cd /vaR/www/`
1. `touch index.html`
1. `vi index.html`

## DHCP

1. `sudo apt install isc-dhcp-server`
1. `cd /etc/dhcp/` 
1. `vi dhcpd.conf`

Conf:

 
```default-lease-time 600;
max-lease-time 7200;
authoritative;
 
subnet 172.16.150.0 netmask 255.255.255.0 {
 range 172.16.150.100 172.16.150.150;
  option routers 172.16.150.2;
 option domain-name-servers 8.8.8.8;
}
```

## Traveller

Seems pretty easy:

1. `ssh-keygen`
1. `ssh to jump`
1. `vi ~/.ssh/authorized_keys`
1. copy .pub key from travller
1. `:wq`
1. Done!