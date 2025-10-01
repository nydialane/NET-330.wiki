[Lab 6-1: NAT Configuration - Static NAT](https://github.com/nydialane/NET-330/wiki/Week-6-%E2%80%90-NAT#lab-6-1-nat-configuration---static-nat)

[Lab 6-2: NAT Configuration - PAT](https://github.com/nydialane/NET-330/wiki/Week-6-%E2%80%90-NAT#lab-6-2-nat-configuration--)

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

## Configure Router Interfaces

### On Router 1: 

FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8

### On Router 2: 

FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8

## Configure Routing

### On Router 1: 

Set the Default Route (or Gateway of Last Resort) to Router 2

`ip route 0.0.0.0 0.0.0.0 30.0.0.2`


## Configure PAT on Router 1

### Define "Inside" and "Outside" interfaces

`interface fa0/0`

`ip nat inside`

`exit`

`interface serial 0/0/0`

`ip nat outside`

### Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)

`ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

### Create an access-list that defines which internal IP's can use the Public IP pool test

`access-list 1 permit 192.168.0.0 0.0.0.255`

### Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.

`ip nat inside source list 1 pool test overload`


## Testing:
connect the web service on the server (20.0.0.2) from the browser on multiple PC's

### To verify PAT on R1 (It show how TCP ports are used to track connections in the  NAT Table):

`show ip nat translation`

or

`sh ip nat trans`

<img width="581" height="134" alt="image" src="https://github.com/user-attachments/assets/ba4579d3-f811-4fe2-94c4-11a5aa10b777" />
