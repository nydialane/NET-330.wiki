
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
