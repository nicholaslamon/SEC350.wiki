## VYOS
vyOS is weird and I don't totally know how I feel about it yet. It "sort of" operates like Cisco's OS with commands like "configure" and saving commands to the running config, but other than that it's a little funky. For example, setting a hostname is done via entering `configure` and then using `set system host-name [name]`. Saving things to the running config is done after your commands have been ran, and then inputting `commit` and then `save`.

Using `show interfaces` in configure mode will also display information about the ethernet interfaces on that device, which can be handy for seeing the config (dhcp/manual, etc).

Setting addresses up is done with the `set interfaces ethernet eth[#] address [address]/[cidr]`.

Static routes are also done with `set protocols static route [from]/[cidr] next-hop [gateway]`, so for example if you wanted a network to be able to reach the internet, you would do `set protocols static route 0.0.0.0/0 netxt-hop [gateway]`.

Name servers can be assigned via `set system name-server [address]`

NAT sucked in Cisco but doesn't seem tooooo bad in vyOS. `set nat source rule [num] description [something about this being a nat to and from]`, `set nat source rule 10 outbound-interface eth[#]`, `set nat source rule 10 source address [address]/[cidr]`, and lastly `set nat source rule 10 translation address masquerade`.

DNS forwarding is pretty straight forward, just sends DNS info into a network.
`set service dns forwarding listen-address [address]` where the address is the inward facing address, `set service dns forwarding allow-from [network address]/[cidr]`, `set service dns forwarding system`.

REMEMBER TO COMMIT AND SAVE EVERY COMMAND RUN OR YOU WILL CRY.


***


## SYSLOG

A syslog server is created via running the rsyslog process with systemctl. For this to work, port 514 needs to be open permanently for UDP and TCP. Once open, in the /etc/rsyslog.conf file, the `Provides UDP/TCP syslog reception" lines underneath need to be uncommented.

Creating a client, you need to create a file in the following location /etc/rsyslog.d/[file].conf. That file needs the following info in it: `user.notice [either 1 or 2 @, 1 for UDP, 2 for TCP][syslog server address]` ex: `user.notice @172.16.50.5`. All set!