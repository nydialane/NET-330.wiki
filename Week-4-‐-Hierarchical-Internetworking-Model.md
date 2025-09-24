# Lab 4-1 [Packet Tracer]

<img width="1623" height="670" alt="image" src="https://github.com/user-attachments/assets/072644fc-b390-46fc-89eb-9a6968291d71" />

## VLSM Table:

| VLAN Name         | VLAN # | Net/Mask           | Default Gateway   |
|-------------------|--------|--------------------|-------------------|
| West Clinic       | 100    | 192.168.10.0/24    | 192.168.10.1      |
| West Admin        | 110    | 192.168.11.0/24    | 192.168.11.1      |
| Central Clinic    | 200    | 192.168.20.0/24    | 192.168.20.1      |
| Central Admin     | 210    | 192.168.21.0/24    | 192.168.21.1      |
| East Clinic       | 300    | 192.168.30.0/24    | 192.168.30.1      |
| East Admin        | 310    | 192.168.31.0/24    | 192.168.31.1      |
| Backbone (future) | 50     | 192.168.50.0/24    | *(not specified)* |


### Naming VLANS:

`conf t`

`vlan 100`

`name WestClinic` [If you want a space in the name then use quotes]

`exit`

### Assigning IP to VLAN:

`conf t` 

`interface vlan 100`

`ip address 192.168.10.1 255.255.255.0` [don't forget subnet mask]

`exit`

### Trunk ports:

`conf t`

`interface GigabitEthernet1/0/2`

`switchport trunk encapsulation dot1q`

`switchport mode trunk`

`switchport trunk allowed vlan 100,110`

`exit`

### SAVE!

`copy run start` [must be in #]
