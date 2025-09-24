# Lab 5-1: Small Enterprise-Class Lab

## IP Address/Subnetting Setup:

<img width="762" height="209" alt="image" src="https://github.com/user-attachments/assets/ed291ad6-25c8-42f7-bbd1-e21e856e57df" />

## Packet Tracer Workspace:

<img width="1222" height="609" alt="image" src="https://github.com/user-attachments/assets/ecfd2f45-b867-4769-b6fc-fe4458d96525" />

## IMPORTANT!! Boot up vlan 1

On Hospital Router:

`conf t`

`interface vlan 1`

`no shutdown`


***

## Configure Hospital Router: 

### Enable Routing -

`enable`

`config t`

`ip routing`


### Add VLANs to Router -

`vlan 100`

`name Clinic`

`exit`

**[REPEAT FOR ALL VLANS]**


### Assigning IP addresses to VLAN interfaces - 

`conf t`

`interface vlan 1`

`ip address 10.1.7.1 255.255.255.0`

`exit`

**[REPEAT FOR ALL VLANS]**

### Configure trunk ports -

`interface FastEthernet0/1` [North-Core] or `interface FastEthernet0/2` [South-Core]

`switchport trunk encapsulation dot1q`

`switchport mode trunk`

`switchport trunk allowed vlan 100,200,300`


`interface FastEthernet0/3` [Data-Center-Core-Switch]

`switchport trunk encapsulation dot1q`

`switchport mode trunk`

`switchport trunk allowed vlan 1`


**SAVE!!**

`copy run start` [Must be done in #]


***

## Configure North-Core & South-Core: 

### Add VLANS

`conf t`

`vlan 100`

`name Clinic`

**[REPEAT FOR ALL VLANS]**

## Configure trunk ports:

`interface FastEthernet0/1` [Hospital-Router]

`switchport mode trunk`

`switchport trunk allowed vlan 100,200,300`

`interface FastEthernet0/2` [North-Wing] or [South-Wing]

`switchport mode trunk`

`switchport trunk allowed vlan 100,200,300`

**SAVE!!**

`copy run start` [Must be done in #]

***

## Configure North-Wing-Edge & South-Wing-Edge: 


### Add VLANS

`conf t`

`vlan 100`

`name Clinic`

**[REPEAT FOR ALL VLANS]**

### Assign 6 ports to Clinic:

`interface range FastEthernet0/5-10`

`switchport access vlan 100`

`exit`

### Assign 6 ports to Office:

`interface range FastEthernet0/11-16`

`switchport access vlan 300`

### Assign 4 ports to Visitor

`interface range FastEthernet0/17-20`

`switchport access vlan 200`

### Configure trunk port

`interface FastEthernet0/1` [Core Switch]

`switchport mode trunk`

`switchport trunk allowed vlan 100,200,300`

**SAVE!!**

`copy run start` [Must be done in #]


## Configure DHCP Server: 

Assign address to server - 

10.1.7.2 

255.255.255.0

DG - 10.1.7.1

### Create DHCP Pools

On Server: Services --> DHCP --> On

- Must keep the default serverPool

- Assign name, default gateway, start IP for DHCP pool, subnet mask(!!), and max users in the pool (there is no end IP for pool)

make the serverPool vlan 1