# <Exo 2 : DHCP>

**Auteur:**  Matthieu Decreme
**Date :** 11-11-25

---

## 1. 🐞 Bug Report

### **Description du système** : 
L’entreprise WoodyToys utilise une infrastructure réseau locale basée sur le domaine woodytoys.lab. Le réseau est organisé comme suit :
- Plage d’adresses IP : 192.168.0.0/24
- Routeur :
> - Adresse IP : 192.168.0.254
> - Connecté à Internet
> - Fait office de passerelle pour le réseau local
- Switch central :
> - Relie tous les équipements du réseau local
- Clients :
> - Deux postes de travail : direction et atelier 
> - Systèmes d’exploitation : Linux
> - Configuration IP : dynamique via DHC
- Serveurs :
> - Serveur DHCP :
> > - Adresse IP : 192.168.0.1
> > - Attribue les adresses IP aux clients
> - Serveur DNS (résolveur) :
> > - Adresse IP : 192.168.0.2
> > - Résout les noms de domaine pour les clients internes

### **Circonstances du bug** : 
Le problème est apparu pendant les congés annuels, après le passage d’un consultant dans l’entreprise. Depuis, les utilisateurs constatent un comportement étrange du réseau :
- Un seul poste peut se connecter à Internet à la fois.
- La connexion est instable et intermittente.
- Lorsqu’un poste perd la connexion, un autre poste la récupère immédiatement.

### **Bug observé**:
- **Résultat obtenu :**  
  Seul un poste de travail peut accéder à Internet à la fois. La connexion est instable et change de machine sans intervention humaine. Lorsqu’un poste perd sa connexion, un autre la récupère immédiatement.

- **Résultat attendu :**  
  Tous les postes de travail devraient pouvoir accéder à Internet simultanément, de manière stable et continue.


---

## 2. 🔍 Collecte des symptômes


### 🔍 Analyse des logs du serveur DHCP

#### 🛠️ Outil utilisé :
- **Nom de l'outil :** Logs du service DHCP
- **Machine utilisée :** Serveur DHCP (`192.168.0.1`)
- **Output attendu :** Attribution d'une adresse IP unique à chaque client connecté
- **Output obtenu :** Attribution d'une seule adresse IP (`192.168.0.10`) partagée entre deux machines
> <img width="914" height="343" alt="image" src="https://github.com/user-attachments/assets/7b29cc61-7be2-4564-afba-24a686dde253" /> 
> Logs du serveur DHCP
> <img width="988" height="248" alt="image" src="https://github.com/user-attachments/assets/0243fa94-6664-426f-b8b1-2342a1936c02" />
> Echange vu sur wireshark
#### 📋 Observations :
1. Juste après le démarrage du service DHCP, un premier **broadcast DHCP Discover** est reçu depuis la machine `0e:64:7c:12:f3:46`.
2. Le serveur répond avec une **offre DHCP** proposant l’adresse IP `192.168.0.10`.
3. Avant la fin de cette transaction, un deuxième **broadcast Discover** est reçu depuis une autre machine `4e:19:cf:bd:07:10`.
4. Le serveur indique qu’il **n’a plus d’adresse IP disponible** et ne propose rien.
5. L’échange initial se termine correctement : `0e:64:7c:12:f3:46` reçoit l’adresse IP `192.168.0.10`.
6. La machine `4e:19:cf:bd:07:10` continue d’envoyer des **broadcasts DHCP Discover** sans réponse.
7. Après un certain temps, le serveur attribue finalement l’adresse `192.168.0.10` à `4e:19:cf:bd:07:10`, probablement parce qu’elle a été libérée.
8. La machine `0e:64:7c:12:f3:46` perd alors sa connectivité, n’ayant plus d’adresse IP.

#### 🔎 Analyse :
Le serveur DHCP ne dispose que d’une seule adresse IP disponible (`192.168.0.10`). Cette adresse est attribuée à un seul poste à la fois, ce qui explique pourquoi **un seul poste peut se connecter à Internet**. Lorsque l’adresse est libérée, elle est réattribuée à un autre poste, provoquant une perte de connectivité pour le précédent.

---

## 3. 🧠 Identification et description du problème

### Bug identifié :
L’entreprise ne parvient pas à fournir une connexion Internet stable et simultanée à plusieurs postes de travail.

### Indice :
Les logs du serveur DHCP montrent qu’il ne parvient pas à répondre à plusieurs requêtes DHCP Discover. Il attribue une seule adresse IP (`192.168.0.10`) et indique qu’il n’a plus d’adresses disponibles pour les autres machines.

### Hypothèse :
Le serveur DHCP dispose d’un pool d’adresses IP trop restreint, probablement limité à une seule adresse (`192.168.0.10`).

---

## 4. 🛠️ Proposition de solution

Une fois le problème identifié, il faut le corriger.

### À inclure :
- **Explication des changements effectués**
- **Validation de la résolution** :
  - Commandes utilisées pour prouver que le bug est résolu
  - Preuve visuelle (screenshot ou output)

