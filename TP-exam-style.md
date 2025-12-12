# 🖧 TP Réseaux — Tutoriel pas à pas

Ce tutoriel reprend le fichier de configuration fourni et le transforme en un guide clair pour comprendre et reproduire un TP réseaux.  
On y retrouve les **VLAN**, la **configuration des routeurs et switchs L3/L2**, le **DHCP**, le **NAT**, l’**OSPF**, et les **ACL**.

---

## 🎯 Objectifs du TP
- Mettre en place une architecture multi‑VLAN (IT, COMPTA, SERVEUR).
- Configurer un routeur R1 avec OSPF, NAT et ACL.
- Déployer deux switchs L3 redondants avec routage inter‑VLAN.
- Gérer le DHCP pour le VLAN COMPTA.
- Assurer la redondance et éviter les boucles avec Spanning Tree.

---

## 🗂️ Plan d’adressage

| VLAN   | Nom     | Réseau            | Passerelle         |
|--------|---------|-------------------|--------------------|
| 10     | IT      | 192.168.10.0/24   | 192.168.10.1       |
| 20     | COMPTA  | 192.168.20.0/24   | 192.168.20.2       |
| 30     | SERVEUR | 192.168.30.0/24   | 192.168.30.1       |

### Liens entre équipements
- **R1 ↔ SwL3_gauche** : 192.168.0.0/30  
  - R1 : 192.168.0.1  
  - SwL3_gauche : 192.168.0.2  

- **R1 ↔ SwL3_droite** : 192.168.0.4/30  
  - R1 : 192.168.0.5  
  - SwL3_droite : 192.168.0.6  

- **Lien WAN (vers Internet)** : 88.0.0.0/30  
  - R1 : 88.0.0.1  

---

## 📦 DHCP

- Pool pour VLAN 20 (COMPTA) :  
  - **Start IP** : 192.168.20.3  
  - **Passerelle** : 192.168.20.2 (SwL3_droite)  
- Serveur DHCP : 192.168.30.3 (dans VLAN SERVEUR).

---

## 🔐 ACL & NAT

- ACL 1 : `permit 192.168.0.0 0.0.255.255`  
- NAT : surcharge (`overload`) sur l’interface WAN `se0/0/0`.

---

## ⚙️ Configuration du Routeur R1

```plaintext
hostname R1

router ospf 1
 network 192.168.0.0 0.0.0.3 area 0
 network 192.168.0.4 0.0.0.3 area 0
 network 88.0.0.0 0.0.0.3 area 0
 default-information originate

ip route 0.0.0.0 0.0.0.0 se0/0/0

access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface se0/0/0 overload

interface g0/0 
 ip address 192.168.0.1 255.255.255.252
 ip nat inside
 no shut

interface g0/1
 ip address 192.168.0.5 255.255.255.252
 ip nat inside
 no shut

interface se0/0/0
 ip address 88.0.0.1 255.255.255.252
 ip nat outside
 no shut
```

👉 **Explication** :  
- OSPF annonce les réseaux internes et le WAN.  
- La route par défaut envoie tout vers Internet.  
- NAT permet aux VLAN internes de sortir vers Internet via l’IP publique.  

---

## ⚙️ Configuration du Switch L3 Gauche

```plaintext
hostname SwL3_gauche
ip routing
ip default-gateway 192.168.0.1

router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.0.0 0.0.0.3 area 0

spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
spanning-tree vlan 30 root primary

interface VLAN 10
 ip address 192.168.10.1 255.255.255.0
 no shut
interface VLAN 20
 ip address 192.168.20.1 255.255.255.0
 no shut
interface VLAN 30
 ip address 192.168.30.1 255.255.255.0
 no shut

interface fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shut

interface fa0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shut

interface g0/1
 no switchport
 ip address 192.168.0.2 255.255.255.252
 no shut
```

👉 **Explication** :  
- Routage inter‑VLAN activé (`ip routing`).  
- Chaque VLAN reçoit une IP de passerelle.  
- Spanning Tree définit ce switch comme **root primaire** pour IT et SERVEUR.  

---

## ⚙️ Configuration du Switch L3 Droit

```plaintext
hostname SwL3_droite
ip routing
ip default-gateway 192.168.0.5

router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.0.4 0.0.0.3 area 0

spanning-tree vlan 10 root secondary
spanning-tree vlan 20 root primary
spanning-tree vlan 30 root secondary

interface VLAN 10
 ip address 192.168.10.2 255.255.255.0
 no shut

interface VLAN 20
 ip helper-address 192.168.30.3
 ip address 192.168.20.2 255.255.255.0
 no shut

interface VLAN 30
 ip address 192.168.30.2 255.255.255.0
 no shut

interface fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shut

interface fa0/2
 switchport mode trunk
 switchport trunk allowed vlan 20
 no shut

interface g0/1
 no switchport
 ip address 192.168.0.6 255.255.255.252
 no shut
```

👉 **Explication** :  
- Ce switch est **root primaire** pour COMPTA.  
- Le `ip helper-address` permet aux PC du VLAN 20 d’obtenir une IP via le serveur DHCP du VLAN 30.  

---

## ⚙️ Configuration des Switchs L2

### Switch L2 gauche
```plaintext
hostname Switch_gauche

vlan 10 name IT
vlan 20 name COMPTA
vlan 30 name SERVEUR

interface f0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shut

interface f0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shut

interface f0/3
 switchport mode access
 switchport access vlan 10
 no shut

interface f0/4
 switchport mode access
 switchport access vlan 10
 no shut

interface f0/5
 switchport mode access
 switchport access vlan 20
 no shut
```

### Switch L2 droit
```plaintext
hostname Switch_droite

vlan 10 name IT
vlan 20 name COMPTA
vlan 30 name SERVEUR

interface f0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shut

interface f0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shut

interface f0/3
 switchport mode access
 switchport access vlan 20
 no shut

interface f0/4
 switchport mode access
 switchport access vlan 20
 no shut
```

👉 **Explication** :  
- Les switchs L2 servent uniquement à propager les VLANs et connecter les PC.  
- Les trunks assurent la liaison avec les switchs L3.  

---

## ✅ Résumé du TP

1. **R1** : OSPF + NAT + ACL + route par défaut.  
2. **SwL3_gauche** : routage inter‑V