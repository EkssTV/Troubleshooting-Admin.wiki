-----
ip fixes : 

VLAN 40 IT
192.168.40.2 : pc IT 2 
192.168.40.252 : switch
192.168.40.1 : router

VLAN 20 SRV
192.168.20.3 : server 2
192.168.20.1 : router

VLAN 30 PRD
192.168.30.1 : router

192.168.10.2 : server DHCP
192.168.10.1 : router

----Pool server DHCP 
gateaway 192.168.30.1
dns 192.168.20.3
start ip 192.168.30.2
range 50

---COnfig r1

en
conf t
hostname R1

!interfaces
interface g0/0
no shut

interface g0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
no shut

interface g0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
ip helper-address 192.168.10.2
no shut

interface g0/0.40
encapsulation dot1Q 40
ip address 192.168.40.1 255.255.255.0
no shut


interface g0/1
ip address 192.168.10.1 255.255.255.0
no shut

router rip
version 2
network 192.168.10.0
network 192.168.20.0
network 192.168.30.0
network 192.168.40.0

-- config s1
en
conf t
hostname S1
ip default-gateway 192.168.20.1

!interface 
interface vlan 20 
ip address 192.168.20.252 255.255.255.0
no shut 

interface fa0/1
switchport mode access
switchport access vlan 40
no shut

interface fa0/2
switchport mode access
switchport access vlan 20
no shut

interface fa0/3
switchport mode access
switchport access vlan 30
no shut

interface fa0/4
switchport mode trunk
switchport trunk allowed vlan 20,30,40
no shut

! Creation des vlans
vlan 20 
name SRV
exit
vlan 30
name PRD
exit
vlan 40
name IT
exit



