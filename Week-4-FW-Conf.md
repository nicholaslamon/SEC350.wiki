### fw01

```
firewall {
    name DMZ-to_WAN {
    }
    name DMZ-to-LAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
        rule 10 {
            action accept
            description "Allow logging from Web01 to Log01"
            destination {
                address 172.16.200.10
                port 1514
            }
            protocol udp
            state {
                established enable
            }
        }
    }
    name DMZ-to-WAN {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            state {
                established enable
            }
        }
    }
    name LAN-to-DMZ {
        default-action drop
        enable-default-log
        rule 10 {
            action accept
            description "Allow LAN access to Web01"
            destination {
                address 172.16.50.3
                port 80
            }
            protocol tcp
        }
    }
    name LAN-to-WAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
        }
    }
    name WAN-to-DMZ {
        default-action drop
        description "Allow WAN Access to Web01 HTTP"
        enable-default-log
        rule 10 {
            action accept
            destination {
                port 80
            }
            protocol tcp
        }
    }
    name WAN-to-LAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
    }
}
interfaces {
    ethernet eth0 {
        address 10.0.17.121/24
        description SEC350-WAN
        hw-id 00:50:56:b3:8b:68
    }
    ethernet eth1 {
        address 172.16.50.2/29
        description NICK-DMZ
        hw-id 00:50:56:b3:14:49
    }
    ethernet eth2 {
        address 172.16.150.2/24
        description NICK-LAN
        hw-id 00:50:56:b3:49:d8
    }
    loopback lo {
    }
}
nat {
    source {
        rule 10 {
            description "NAT FROM DMZ to WAN"
            outbound-interface eth0
            source {
                address 172.16.50.0/29
            }
            translation {
                address masquerade
            }
        }
        rule 15 {
            description NATFROM150TOOUT
            outbound-interface eth0
            source {
                address 172.16.150.0/24
            }
            translation {
                address masquerade
            }
        }
        rule 20 {
            description "NAT from MGMT to WAN"
            outbound-interface eth0
            source {
                address 172.16.200.0/28
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    rip {
        interface eth2 {
        }
        network 172.16.50.0/29
    }
    static {
        route 0.0.0.0/0 {
            next-hop 10.0.17.2 {
            }
        }
        route 172.16.200.0/28 {
        }
    }
}
service {
    dns {
        forwarding {
            allow-from 172.16.50.0/29
            allow-from 172.16.150.0/24
            listen-address 172.16.50.2
            listen-address 172.16.150.2
            system
        }
    }
    ssh {
        listen-address 0.0.0.0
        listen-address 10.0.17.121
    }
}
system {
    config-management {
        commit-revisions 100
    }
    conntrack {
        modules {
            ftp
            h323
            nfs
            pptp
            sip
            sqlnet
            tftp
        }
    }
    console {
        device ttyS0 {
            speed 115200
        }
    }
    host-name fw01-nick
    login {
        user nick {
            authentication {
                encrypted-password $6$Sk3BFwYKvApxpWUC$cc/avL4BSBBO3TWP3gPTa9uAVaxXGgU2drKZXFHrxsTDmRZmZkfKl9qnb3y3/7RVewr1CY2J99ULDzT2dK/HV/
                public-keys asdf {
                    key AAAAB3NzaC1yc2EAAAADAQABAAABgQDPB8QnLmNxoiMk1qWJJBZGhmNz1XeKvcTaFVcopHkEh6uO2/RFZy9EAKQAYxO3UqLjhceXqHH8vEBtCV4yGlt1g6rAxFeNYABW5yGydX9XsmLIFHGI2ncv0J8YYIDI90YoN2VvpPAZgqabdkNya//DSh54J9Ez7rRiC5azSEjHeDfV+Z2VES3KPCkCc/vpvWe5idtxaXN61c0381/ZcPHCPnFr3onoLBx+ADxv2lFEboeLNynPf7JvaaCGmfdvt20d1NCjI1RuCNxVWLIy0NKdaOGTmLs2yZl48rB/veDQp/A2an6bRm0NkYicaqzcGhoAu3dJRgIuP6/VRh9R1tIByjNpsBD20Vhb0Q3fGTtTqDL2shw3WVmKff5fYkY+CwZZrobVGBo9Vzk3G8JM0XZAieAuLK5zItbeWrZo0tG+0xVeF2gHe4ROopdw7u2HigsFaa47g3pZ5DX8zhPKzLrFeyUz/CbLWgZLrZe/F3dke/S/XO4/CuT0QpoHBkOyG3s=
                    type ssh-rsa
                }
            }
            full-name "Nick Lamon"
        }
        user vyos {
            authentication {
                encrypted-password $6$GIAlngERk0u6WWqN$8g1QasS82M0Whl724jeDfwYFQpyWfOWtkOAuBxPBZTLOx17zqHurjmfrxrBuM8wDsoR5RpHMqBo6KoND5gqIB.
            }
        }
    }
    name-server 8.8.8.8
    ntp {
        server time1.vyos.net {
        }
        server time2.vyos.net {
        }
        server time3.vyos.net {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
        host 172.16.50.5 {
            facility authpriv {
                level info
            }
        }
    }
}
zone-policy {
    zone DMZ {
        from LAN {
            firewall {
                name LAN-to-DMZ
            }
        }
        from WAN {
            firewall {
                name WAN-to-DMZ
            }
        }
        interface eth1
    }
    zone LAN {
        from DMZ {
            firewall {
                name DMZ-to-LAN
            }
        }
        from WAN {
            firewall {
                name WAN-to-LAN
            }
        }
        interface eth2
    }
    zone WAN {
        from DMZ {
            firewall {
                name DMZ-to-WAN
            }
        }
        from LAN {
            firewall {
                name LAN-to-WAN
            }
        }
        interface eth0
    }
}


// Warning: Do not remove the following line.
// vyos-config-version: "bgp@2:broadcast-relay@1:cluster@1:config-management@1:conntrack@3:conntrack-sync@2:dhcp-relay@2:dhcp-server@6:dhcpv6-server@1:dns-forwarding@3:firewall@7:flow-accounting@1:https@3:interfaces@25:ipoe-server@1:ipsec@8:isis@1:l2tp@4:lldp@1:mdns@1:nat@5:nat66@1:ntp@1:openconnect@1:ospf@1:policy@2:pppoe-server@5:pptp@2:qos@1:quagga@9:rpki@1:salt@1:snmp@2:ssh@2:sstp@4:system@22:vrf@3:vrrp@3:vyos-accel-ppp@2:wanloadbalance@3:webproxy@2"
// Release version: 1.4-rolling-202202030910
```

### FWMGMT

```
firewall {
    name LAN-to-MGMT {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
        rule 10 {
            action accept
            description "Some shit"
            destination {
                address 172.16.200.10
                port 1514
            }
            protocol udp
        }
        rule 15 {
            action accept
            destination {
                address 172.16.200.10
            }
            protocol icmp
        }
    }
    name MGMT-to-LAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
        rule 10 {
            action accept
            state {
                established enable
            }
        }
    }
}
interfaces {
    ethernet eth0 {
        address dhcp
        address 172.16.150.3/24
        hw-id 00:50:56:b3:7e:04
    }
    ethernet eth1 {
        address dhcp
        address 172.16.200.2/28
        hw-id 00:50:56:b3:81:d1
    }
    loopback lo {
    }
}
nat {
    source {
        rule 10 {
            description "NAT FROM MGMT TO LAN"
            outbound-interface eth0
            source {
                address 172.16.200.0/28
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    rip {
        interface eth0 {
        }
        network 172.16.200.0/28
    }
    static {
        route 0.0.0.0/0 {
            next-hop 172.16.150.2 {
            }
        }
    }
}
service {
    dns {
        forwarding {
            allow-from 172.16.150.0/24
            allow-from 172.16.200.0/28
            listen-address 172.16.200.2
            system
        }
    }
    ssh {
        listen-address 0.0.0.0
    }
}
system {
    config-management {
        commit-revisions 100
    }
    conntrack {
        modules {
            ftp
            h323
            nfs
            pptp
            sip
            sqlnet
            tftp
        }
    }
    console {
        device ttyS0 {
            speed 115200
        }
    }
    host-name fw-mgmt
    login {
        user vyos {
            authentication {
                encrypted-password $6$mf19vObjaWPFXBss$atQjHUYcQ4jcoh0uqJUwX.ODdXdeyhMubm6MSjO9X1TlfNMq5keBseECRfAu.e.9CGaW2p3Pjiblj5ax.wjMG1
                plaintext-password ""
            }
        }
    }
    name-server 172.16.150.2
    ntp {
        server time1.vyos.net {
        }
        server time2.vyos.net {
        }
        server time3.vyos.net {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
    }
}
zone-policy {
    zone LAN {
        from MGMT {
            firewall {
                name MGMT-to-LAN
            }
        }
        interface eth0
    }
    zone MGMT {
        from LAN {
            firewall {
                name LAN-to-MGMT
            }
        }
        interface eth1
    }
}


// Warning: Do not remove the following line.
// vyos-config-version: "bgp@2:broadcast-relay@1:cluster@1:config-management@1:conntrack@3:conntrack-sync@2:dhcp-relay@2:dhcp-server@6:dhcpv6-server@1:dns-forwarding@3:firewall@7:flow-accounting@1:https@3:interfaces@25:ipoe-server@1:ipsec@8:isis@1:l2tp@4:lldp@1:mdns@1:nat@5:nat66@1:ntp@1:openconnect@1:ospf@1:policy@2:pppoe-server@5:pptp@2:qos@1:quagga@9:rpki@1:salt@1:snmp@2:ssh@2:sstp@4:system@22:vrf@3:vrrp@3:vyos-accel-ppp@2:wanloadbalance@3:webproxy@2"
// Release version: 1.4-rolling-202202030910


```