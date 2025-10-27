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


# 9-2 Build a Network Challenge 2- BGP
