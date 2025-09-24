# Lab 3‐3: DHCP Server

<img width="1535" height="567" alt="image" src="https://github.com/user-attachments/assets/777a6919-95fa-43a4-ad6a-c5319ade54d3" />

## How to create pools

- Based on [VLSM Table](https://github.com/nydialane/NET-330/wiki/Week-2-%E2%80%90-VLSM#1-design-addressing)

- On Server: Services --> DHCP --> On

- Must keep the default serverPool

- Assign name, default gateway, DNS server (if applicable), start IP for DHCP pool, subnet mask(!!), and max users in the pool (there is no end IP for pool)

<img width="1004" height="608" alt="image" src="https://github.com/user-attachments/assets/a68d6612-e404-4b7c-b04c-4a7508f040cd" />

## Assigning ip helper addresses

DHCP requests are broadcasts and cannot cross a router without help

On routers:

- `conf t`

- `interface vlan 100`

- `ip helper-address 10.1.10.2` [IP address is the DHCP server IP]
