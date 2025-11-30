# 📘 TP2 – DHCP avec Routeur et Serveur

---

## 🖥️ Configuration des adresses IP fixes
- **192.168.0.2** → Serveur DHCP  
- **192.168.0.3** → Serveur DNS & WWW  
- **192.168.0.4** → PC1  

---

## ⚙️ Étapes de configuration dans Packet Tracer

### 1️⃣ Activer le service DHCP sur le serveur
- Onglet *Services → DHCP*  
- Cliquer sur **On** pour activer  

### 2️⃣ Définir un pool DHCP
- **Default Gateway** : `192.168.10.1`  
- **DNS Server** : `192.168.0.3`  
- **Start IP Address** : `192.168.10.2`  
- **Maximum Number of Users** : `100`  

---

## 🚦 Configuration du routeur R1

```bash
en
conf t
hostname R1

! Interface vers le réseau du serveur
interface G0/0
ip address 192.168.0.1 255.255.255.0
no shut

! Interface vers le réseau des clients
interface G0/1
ip address 192.168.10.1 255.255.255.0
ip helper-address 192.168.0.2
no shut

! Routage RIP
router rip
version 2
network 192.168.10.0
network 192.168.0.0
