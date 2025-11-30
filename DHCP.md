# 🌐 Introduction au DHCP 

Le **DHCP (Dynamic Host Configuration Protocol)** est un protocole réseau qui permet 
d’attribuer automatiquement des paramètres IP aux machines d’un réseau.  
Grâce à lui, les administrateurs n’ont pas besoin de configurer manuellement chaque poste.

## ✨ Avantages du DHCP
- Attribution **automatique** des adresses IP
- Configuration centralisée et **plus simple** à gérer
- Réduction des erreurs de configuration
- Possibilité d’exclure certaines adresses pour les équipements critiques (routeur, serveur, etc.)

## ⚙️ Rôle dans Packet Tracer
Dans Cisco Packet Tracer, le DHCP peut être configuré :
- Sur un **routeur**
- Sur un **serveur dédié** 

Une fois activé, les PC du réseau peuvent obtenir leur configuration IP en choisissant 
l’option **DHCP** dans l’onglet *Desktop → IP Configuration*.

---
## Commande a retenir 

- Sur l'interface d'un router coté client DHCP (le client est hors du réseaux du server DHCP donc doit laisser passer un broadcast)

> `ip helper-address A.B.C.D` => address' server DHCP
