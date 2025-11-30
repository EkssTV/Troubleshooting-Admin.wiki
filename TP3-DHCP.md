# 📘 TP2 – DHCP avec VLANs et serveur séparé

## 🖥️ Plan d’adressage
- **VLAN 40 – IT**
  - `192.168.40.2` → PC IT2  
  - `192.168.40.252` → Switch S1  
  - `192.168.40.1` → Gateway (R1)  
- **VLAN 20 – SRV**
  - `192.168.20.3` → Server 2  
  - `192.168.20.1` → Gateway (R1)  
- **VLAN 30 – PRD (clients DHCP)**
  - `192.168.30.1` → Gateway (R1)  
- **Réseau 10 – Serveur DHCP**
  - `192.168.10.2` → DHCP Server  
  - `192.168.10.1` → Gateway (R1)  

## 📦 Pool DHCP (sur le serveur)
- Gateway : `192.168.30.1`  
- DNS Server : `192.168.20.3`  
- Start IP Address : `192.168.30.2`  
- Maximum Number of Users : `50`  
- Exclusions : `192.168.30.1` (gateway réservé)  

## 🚦 Configuration du routeur R1
```bash
en
conf t
hostname R1

! Interfaces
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

! Routage RIP
router rip
version 2
network 192.168.10.0
network 192.168.20.0
network 192.168.30.0
network 192.168.40.0
```
## 🔧 Configuration du switch S1

```bash
en
conf t
hostname S1
ip default-gateway 192.168.20.1

! Interface de management
interface vlan 20 
ip address 192.168.20.252 255.255.255.0
no shut 

! Ports d’accès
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

! Trunk vers R1
interface fa0/4
switchport mode trunk
switchport trunk allowed vlan 20,30,40
no shut

! Création des VLANs
vlan 20 
 name SRV
exit
vlan 30
 name PRD
exit
vlan 40
 name IT
exit
```

✅ Vérification
* Les clients du VLAN 30 reçoivent une IP via DHCP (192.168.30.2–192.168.30.51).

* Gateway = 192.168.30.1.

* DNS = 192.168.20.3.

* Le serveur DHCP est joignable via le réseau 10.

* Les serveurs du VLAN 20 et le PC IT du VLAN 40 restent en IP fixes.
***
