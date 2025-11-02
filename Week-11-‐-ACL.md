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

PC-1 ping 200.200.200.1 on R1 (shouldn't work)

<img width="487" height="326" alt="image" src="https://github.com/user-attachments/assets/c87d3de0-e085-435c-a328-29d3f55ef3b9" />

Pinging PC-5 (192.169.30.10) from PC-1 (Should work)

<img width="430" height="196" alt="image" src="https://github.com/user-attachments/assets/6e69b268-24af-4534-882f-0392bb34825f" />

Save the config on all router

`copy running-config startup-config`

!!! **SKIP 4 - VTY** !!!

## Bonus Tasks

On R1 -

`ip access-list extended FILTER_ISP`

Configure the network to deny all access from the ISP to the File Server (192.168.20.210). Allow access from any other device.

`deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210`

Configure only Mail access to the Mail Server (192.168.20.200) 

`permit tcp any host 192.168.20.200 eq 25`

Configure only Web access to the Web Server (192.168.20.201)

`permit tcp any host 192.168.20.201 eq 80`

Allow everything else

`permit ip any any`

`exit`

Apply to inbound traffic from ISP

`interface FA0/0`

`ip access-group FILTER_ISP in`

Check Configuration

`show access-lists`

<img width="428" height="109" alt="image" src="https://github.com/user-attachments/assets/3b973cdf-af24-4076-9ab1-1a92d51cf56a" />







