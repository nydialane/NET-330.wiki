# VLSM Table:

<img width="926" height="548" alt="image" src="https://github.com/user-attachments/assets/148b114c-0949-4052-b572-d40c66645d67" /> 

# Lab 2-1

## 1: Design Addressing


| VLAN | VLAN_NAME   | Hosts Needed | Network    | CIDR | First Host  | Last Host   | Broadcast   |
|------|-------------|--------------|------------|------|-------------|-------------|-------------|
| 200  | StuWireless | 900          | 10.1.0.0   | /22  | 10.1.0.1    | 10.1.3.254  | 10.1.3.255  |
| 210  | FSWireless  | 650          | 10.1.4.0   | /22  | 10.1.4.1    | 10.1.7.254  | 10.1.7.255  | 
| 110  | Student     | 450          | 10.1.8.0   | /23  | 10.1.8.1    | 10.1.9.254  | 10.1.9.255  |
| 1    | Management  | 250          | 10.1.10.0  | /24  | 10.1.10.1   | 10.1.10.254 | 10.1.10.255 |
| 100  | FacStaff    | 200          | 10.1.11.0  | /24  | 10.1.11.1   | 10.1.11.254 | 10.1.11.255 |
| 130  | StuLab1     | 35           | 10.1.12.0  | /26  | 10.1.12.1   | 10.1.12.62  | 10.1.12.63  | 
| 140  | StuLab2     | 35           | 10.1.12.64 | /26  | 10.1.12.65  | 10.1.12.127 | 10.1.12.128 |


## 2: Commands to do things:

### **VLAN Databases**

`conf t`

`vlan 100`

`name FacStaff`

`exit`


### **Assign ports**

`enable`

`config t` [enters configure terminal]

`interface range FastEthernet 0/4-12`

`switchport access vlan 100`

### **Trunk port creation**

`conf t`

`interface fastEthernet 0/1`

`switchport mode trunk`

`switchport trunk allowed vlan 1,100,110,130,140` [choose those that apply]

### **Routing VLANs to IPs**

`interface vlan 100`

`ip address 10.17.11.1 255.255.255.0`


# 3: Where am I? (navigating)

### Modes -

- User EXEC mode `>`

- Privileged EXEC mode `#`

- Global Configuration mode `(config)#`

### Moving Between Modes -

- `enable` or `ena` Used to access Privileged Exec mode

- `config terminal` or `config t` Used to access Global Configuration mode

- `exit` Used to move back one level

- `end` Used to go return right to Privileged EXEC mode

### Bonus Things - 

- `show run` or `show running-config` Used to display active configuration

- `show history` Used to display command history
