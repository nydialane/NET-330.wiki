#  Lab 8.1b - OSPF PT Activity

## Subnet Table:

| Network Name               | Network Address | Subnet Mask       | Default Gateway | Router acting as Gateway |
|-----------------------------|-----------------|-------------------|-----------------|---------------------------|
| Border-to-Data Center       | 10.1.1.0        | 255.255.255.248   | 10.1.1.1        | Border                   |
| East-Router2 to Data Center | 10.1.1.20       | 255.255.255.252   | 10.1.1.21       | East-Router              |
| DataCenter-toWest Router4   | 10.1.1.32       | 255.255.255.252   | 10.1.1.33       | Data Center-Router       |
| East                        | 10.1.20.0       | 255.255.255.0     | 10.1.20.1       | East-Router              |
| West                        | 10.1.40.0       | 255.255.255.0     | 10.1.40.1       | West-Router              |

## Packet Tracer File Setup:

<img width="971" height="710" alt="image" src="https://github.com/user-attachments/assets/a26154b1-8c9f-49c4-8050-66af087d8211" />

## Setting Up OSPF:

### Format -

router ospf **_instance_number_** (usually just 1)

#(config-router) network **_Network address_** **_wildcard mask_** area 0


### west-router:

`router ospf 1`

`network 10.1.40.0 0.0.0.255 area 0`

`network 10.1.1.32 0.0.0.3 area 0`


### east-router:

`router ospf 1`

`network 10.1.20.0 0.0.0.255 area 0`

`network 10.1.1.20 0.0.0.3 area 0`

In CLI:
<img width="502" height="53" alt="image" src="https://github.com/user-attachments/assets/42ef5e2c-a90d-4745-ad14-be1242cb8cdb" />


### datacenter-router:

`router ospf 1`

`network 10.1.1.32 0.0.0.3 area 0`

`network 10.1.1.20 0.0.0.3 area 0`

`network 10.1.1.0 0.0.0.7 area 0`

In CLI:
<img width="570" height="109" alt="image" src="https://github.com/user-attachments/assets/aac41009-3b40-4ea5-b309-4e06a56ad221" />

### border-router

`router ospf 1`

`network 10.1.1.0 0.0.0.7 area 0`

In CLI:
<img width="509" height="95" alt="image" src="https://github.com/user-attachments/assets/6aad9457-31f1-4ade-88f5-611352597d5f" />

# Assignment 8 - OSPF Authentication

## Plain-text authentication:

### Nydia-DataCenter-Router3

`interface GigabitEthernet0/0`

`ip ospf authentication`

`ip ospf authentication-key MYPASS`


### Nydia-West-Router4

`interface GigabitEthernet0/0`

`ip ospf authentication`

`ip ospf authentication-key MYPASS`

### Nydia-DataCenter-Router3

`show ip ospf interface GigabitEthernet0/0`

<img width="518" height="272" alt="image" src="https://github.com/user-attachments/assets/058092a7-ee9c-43f9-b230-99ec136153a1" />


***

## MD5 Authentication

### Nydia-West-Router4

interface gig0/0 ( -> Nydia-DataCenter-Router3)

ip ospf message-digest-key 1 md5 password1 (password1 as an actual value)

ip ospf authentication message-digest

In CLI: 
<img width="492" height="43" alt="image" src="https://github.com/user-attachments/assets/0b2f3a54-1aa0-4c65-aa33-59729836e5ed" />

### Nydia-East-Router2

interface gig0/0 ( -> Nydia-DataCenter-Router3)

ip ospf message-digest-key 1 md5 password2

ip ospf authentication message-digest

In CLI: 
<img width="528" height="46" alt="image" src="https://github.com/user-attachments/assets/d91064ce-fe07-4ea2-b585-4d7c37ed4aed" />


### Nydia-Border-Router1

interface gig0/0 ( -> Nydia-DataCenter-Router3)

ip ospf message-digest-key 1 md5 password3

ip ospf authentication message-digest

In CLI:
<img width="531" height="45" alt="image" src="https://github.com/user-attachments/assets/79113d8a-2deb-41a8-83b1-03928ab9e022" />


### Nydia-DataCenter-Router3

interface gig0/0 ( -> Nydia-East-Router2)

ip ospf message-digest-key 1 md5 password2

ip ospf authentication message-digest

interface gig0/1 ( -> Nydia-west-Router4)

ip ospf message-digest-key 1 md5 password1

ip ospf authentication message-digest

interface gig0/2 ( -> Nydia-Border-Router1)

ip ospf message-digest-key 1 md5 password3

ip ospf authentication message-digest

In CLI:
<img width="635" height="257" alt="image" src="https://github.com/user-attachments/assets/7c851aad-d361-4325-8573-4f0dbaca0051" />

Checking Authentication:

`show ip ospf neighbor`

`show ip ospf interface gig0/1` (interchange for different interfaces)

<img width="640" height="917" alt="image" src="https://github.com/user-attachments/assets/854c75c7-31d7-4750-b369-f42e2285337c" />

* password1 = MYPASS

* password2 = YOURPASS

* password3 = THEIRPASS

 
 