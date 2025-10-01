# **Lab 6-1: NAT Configuration - Static NAT**

## Configuration of Router Interfaces:

### Configure interfaces on Router 1 (R1):

`enable`

`conf t`

`hostname R1`

`interface fastethernet 0/0`

`ip address 10.0.0.1 255.0.0.0`

`no shutdown`

`exit`

`interface serial 0/0/0`

`ip address 20.0.0.2 255.0.0.0`

`no shutdown`

`exit`

### Configure Interfaces on Router 0 (R0)

`enable`

`configure terminal`

`hostname R0`

`interface fastethernet 0/0`

`ip address 30.0.0.1 255.0.0.0`

`no shutdown`

`exit`

`interface serial 0/0/0`

`ip address 20.0.0.1 255.0.0.0`

`clock rate 64000`

`bandwidth 64`

`no shutdown`

`exit`

## Configure Routing:

### On Router 1:

`ip route 30.0.0.0 255.0.0.0 20.0.0.1`

### On Router 0:

`ip route 50.0.0.0 255.0.0.0 20.0.0.2`

## Configure Static NAT on Router 1

### Define "Inside" and "Outside" on your NAT interfaces:

`interface fastEthernet 0/0`

`ip nat inside`

`exit`

`interface serial 0/0/0`

`ip nat outside`

`exit`

### Create the Static Rule:

`ip nat inside source static 10.0.0.2 50.0.0.1`

### Open up the web page of 50.0.0.1 on one of the PC's

<img width="705" height="313" alt="image" src="https://github.com/user-attachments/assets/62853e3b-aac3-41d9-af16-561d294468eb" />


***

# Lab 6-2: NAT Configuration - 