
<img width="1531" height="743" alt="image" src="https://github.com/user-attachments/assets/42584ba6-9356-4b10-a226-c0ce6f11f727" />


# 9-1 Build-a-Network: Challenge 1


### MTL-Router:

`router ospf 1`

`network 172.16.20.0 0.0.0.255 area 0`

`network 172.16.0.0 0.0.0.3 area 0`

### BTV-Dist-Multi-LayerSwitch:

`ip routing`

`router ospf 1`

`network 172.16.5.0 0.0.0.255 area 0`

`network 172.16.6.0 0.0.0.255 area 0`

`network 172.16.10.0 0.0.0.255 area 0`

### MTL-Router:

`router ospf 1`

`network 172.16.0.0 0.0.0.3 area 0`

`network 172.16.10.0 0.0.0.255 area 0`

<img width="860" height="553" alt="image" src="https://github.com/user-attachments/assets/abc6c9cb-5598-4805-8394-1c635200d540" />

# 9-2 Build a Network Challenge 2- BGP

## BTV Router Config

Set default route 0.0.0.0 0.0.0.0 to 192.168.2.1 (ISP):

`ip route 0.0.0.0 0.0.0.0 192.168.2.1`

Use "default-information originate" in OSPF config to send default route to other routers in the area:

`router ospf 1`

`default-information originate`

Use "redistribute ospf 1" in BGP config to advertise all of the Foster 202 Co routes:

`router bgp 3033`

`redistribute ospf 1`

Change IP of fa0/1 to 192.168.2.2/30


## BGP Routing

### BTV Router

`router bgp 3033`

`neighbor 192.168.2.1 remote-as 1010`

### Vermont ISP Router

* **fa0/0 - 192.168.1.1/30**

* **fa0/1 - 192.168.2.1/30**

`router bgp 1010`

`neighbor 192.168.2.2 remote-as 3033`

`neighbor 192.168.1.2 remote-as 2054`

### Pacific ISP Router

* **fa0/0 - 192.168.1.2/30**

* **fa0/1 - 192.168.3.1/30**

* **se0/1/0 - 192.168.4.1/30**

`router bgp 2054`

`neighbor 192.168.1.1 remote-as 1010`

`neighbor 192.168.3.2 remote-as 34908`

`neighbor 192.168.4.2 remote-as 5132`

### Partner Co Router

* **fa0/0 - 192.168.3.2/30**

* **fa0/1 - 10.15.6.1/24**

`router bgp 34908`

`neighbor 192.168.3.1 remote-as 2054`

### Customer Co Router

* **se0/1/0 - 192.168.4.2/30**

* **fa0/1 - 10.200.24.1/24**

`router bgp 5132`

`neighbor 192.168.4.1 remote-as 2054`

## Advertise Networks within that AS

### Partner Co Advertises 10.15.6.0/24

`router bgp 34908`

`network 10.15.6.0 mask 255.255.255.0`

### Customer Co Advertises 10.200.24.1

`router bgp 5132`

`network 10.200.24.0 mask 255.255.255.0`

