# Homework Lab 11-1 Cisco Access-List Assignment


## Create the ACL on router R3:

In global configuration mode, create a standard named ACL called STND-1

`conf t`

`ip access-list standard STND-1`

In standard ACL configuration mode, add a statement that denies any packets with a source address of 192.168.11.0/24.

`deny 192.168.11.0 0.0.0.255`

Permit all other traffic.

`permit any`

Apply the ACL:

Apply the ACL STND-1 as a filter on packets entering R3 through Serial interface 0/0/0.

`interface Serial0/0/0`

`ip access-group STND-1 in`


Ping from PC3 to PC5 should fail

<img width="303" height="49" alt="image" src="https://github.com/user-attachments/assets/a5072d87-8aa0-4744-bfe0-b57c381528f7" />


## Create the extended ACL on R2:

In global configuration mode, create a named extended ACL called EXTEND-1.

`ip access-list extended EXTEND-1`

in extended ACL configuration mode, create the necessary statements to block traffic from the 192.168.10.0/24 network to the host.

`deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1`

Permit all other traffic.

`permit ip any any`

Apply the ACL:

`interface serial 0/0/0`

`ip access-group EXTEND-1 out`

Apply the ACL EXTEND-1 as a filter of outbound packets leaving R2 through Serial interface 0/0/0.

Test the Extended ACL:

From PC-1, ping 200.200.200.1 on R1. These pings should fail, because all traffic from the 192.168.10.0/24 network is filtered when the destination is 200.200.200.1. If the destination is any other address, the pings should succeed. Confirm this by pinging PC-5 (192.169.30.10) from PC-1.

Save the config on all router

`copy running-config startup-config`



