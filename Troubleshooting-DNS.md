# <Troubleshooting DNS>

**Auteur :**  Matthieu Decreme

**Date :** 21-11-25

**Situation :** 1

**IAGs :** Correction de l'orthographe 

---

## 1. Bug Report

### Description du système
L’entreprise **WoodyToys** utilise une infrastructure réseau locale basée sur le domaine `woodytoys.lab`.  
Le réseau est organisé comme suit :

- **Plage d’adresses IP :** `192.168.0.0/24`
- **Routeur :**
  - Adresse IP : `192.168.0.254`
  - Connecté à Internet
  - Sert de passerelle pour le réseau local
- **Switch central :**
  - Relie tous les équipements du réseau local
- **Clients :**
  - Deux postes de travail : direction et atelier
  - Systèmes d’exploitation : Linux
  - Configuration IP : dynamique via DHCP
- **Serveurs :**
  - **DHCP :**
    - Adresse IP : `192.168.0.1`
    - Attribue les adresses IP aux clients
  - **DNS (résolveur) :**
    - Adresse IP : `192.168.0.2`
    - Résout les noms de domaine pour les clients internes
  - **DNS (SOA) :**
    - Adresse IP : `192.168.0.3`
    - Serveur autoritaire du domaine `woodytoys.lab`
  - **Web :**
    - Adresse IP : `192.168.0.4`
    - Héberge le site web du domaine (non pertinent pour ce troubleshooting)
  - **Mail :**
    - Adresse IP : `192.168.0.5`
    - Gère les services mails du domaine (non pertinent pour ce troubleshooting)

### Circonstances du bug
Le directeur signale des problèmes de connexion Internet et d’accès aux services de l’entreprise.

### Bug observé
- **Résultat obtenu :**  
  Les postes de travail parviennent à se connecter à Internet, mais échouent à utiliser le service DNS pour résoudre les adresses (ex. `www.google.com`).
- **Résultat attendu :**  
  Tous les postes de travail devraient pouvoir accéder au service DNS et résoudre les adresses web.

---

## 2. Collecte des symptômes


###  Analyse des logs du résolveur 
#### Outil utilisé
- **Nom de l’outil :** Logs du résolveur DNS
- **Machine utilisée :** Serveur DNS – Résolveur (`192.168.0.2`)
- **Output attendu :**  
  Le résolveur devrait accepter les requêtes des clients, effectuer une requête récursive vers eux, puis lancer des requêtes itératives pour trouver l’adresse demandée.
- **Output obtenu :**  
  Les requêtes des postes de travail sont refusées dès leur arrivée. Aucune recherche n’est initiée par le résolveur.

> ![Logs du résolveur](https://github.com/user-attachments/assets/ccd018cd-0aa3-4ba6-8c62-c27cd6a851bd)  
>> Exemple de refus côté serveur

> ![Client direction – nslookup](https://github.com/user-attachments/assets/f5a775dd-51c4-41ca-85f5-a0a7388d50b8)  
> ![Client direction – dig](https://github.com/user-attachments/assets/124a06dd-a796-4743-b648-6b4519fc9497)  
>> Résultats côté client (direction) avec `nslookup` et `dig`

>![Client direction – ping](https://github.com/user-attachments/assets/82363c09-c875-4ac4-9d0c-63bdca2dd6d4)
>> Résultats côté client (direction) avec `ping`

#### Observations :
1. Les postes de travail arrivent à établir une connexion Internet (ping vers des IP externes fonctionne).
2. Les requêtes DNS envoyées vers le résolveur (`192.168.0.2`) sont refusées ou n’aboutissent pas (tests `nslookup` et `dig`).
3. Les logs du résolveur montrent que les demandes des clients sont rejetées dès l’entrée, sans tentative de résolution récursive.
4. La connectivité réseau est donc présente, mais le service DNS interne n’est pas accessible pour les clients.

#### Analyse :
Les symptômes montrent que la connectivité réseau est fonctionnelle (accès Internet possible), mais que le service DNS interne refuse systématiquement les requêtes des clients. Les logs indiquent que les demandes sont bloquées dès leur arrivée, sans tentative de résolution. Cela suggère un problème de configuration du résolveur entraînant des refus d’accès au service DNS.

---

## 3. Identification et description du problème

### Bug identifié :
Le résolveur DNS (`192.168.0.2`) refuse systématiquement les requêtes des clients internes, empêchant toute résolution de noms de domaine.

### Indice :
- Les logs du résolveur montrent des refus dès l’arrivée des requêtes.
- Les tests (`nslookup`, `dig`) confirment que les clients n’obtiennent aucune réponse.
- La connectivité réseau est fonctionnelle (ping vers Internet possible), ce qui exclut un problème de routage.

### Hypothèse :
La récursion est activée sur le résolveur DNS mais n’est pas autorisée pour la plage d’adresses des clients internes (`192.168.0.0/24`).

---

## 4. Proposition de solution

### Explication des changements effectués

#### Avant modification
<img width="655" height="629" alt="image" src="https://github.com/user-attachments/assets/7236d6e0-b048-4b81-81ae-27907c01f35b" />

> **Configuration du résolveur avant modification :**  
> - La zone de récursion autorisée n’était pas en accord avec le réseau interne (`192.168.0.0/24`).  
> - Le serveur n’acceptait que les requêtes récursives provenant de `192.168.1.0/24` et refusait toutes les autres.

---

#### Après modification
<img width="742" height="470" alt="image" src="https://github.com/user-attachments/assets/433b2a82-f042-4ed7-a113-18d1073a2978" />

> **Configuration du résolveur après modification :**  
> - La zone de récursion autorisée est désormais alignée avec le réseau interne (`192.168.0.0/24`).  
> - Le serveur accepte uniquement les requêtes récursives provenant de `192.168.0.0/24` et de l’adresse loopback (`127.0.0.1`).  
> - Toutes les autres requêtes externes sont refusées, garantissant sécurité et cohérence avec l’infrastructure.

### Validation de la résolution

#### Étapes de vérification
- **Redémarrage du résolveur** : le service DNS a été relancé pour appliquer la nouvelle configuration.  
- **Test avec `dig`** :  
  <img width="738" height="575" alt="image" src="https://github.com/user-attachments/assets/76e1d8a0-590b-4c8d-98d4-6c48b35bf90f" />  
  > La requête est désormais acceptée et résolue correctement.  

- **Test avec `nslookup`** :  
  <img width="496" height="568" alt="image" src="https://github.com/user-attachments/assets/69b7ad72-1c08-4c12-ae42-5be101e41b22" />  
  > La résolution fonctionne également via `nslookup`, confirmant l’accessibilité du service DNS.  

- **Analyse complète via Wireshark** :  
  <img width="1379" height="424" alt="image" src="https://github.com/user-attachments/assets/138f038d-ac4c-486c-94d3-cfb770b52ffa" />  
  > L’échange montre la démarche itérative complète (TLD, serveurs intermédiaires, réponse finale), validant le bon fonctionnement du processus de résolution récursive.

## Conclusion

Le problème rencontré provenait d’une mauvaise configuration du résolveur DNS :  
la récursion était activée mais uniquement autorisée pour une plage d’adresses différente (`192.168.1.0/24`).  
Les postes internes du réseau (`192.168.0.0/24`) étaient donc systématiquement refusés.

Après modification de la configuration afin d’autoriser la récursion pour la plage correcte (`192.168.0.0/24`),  
les tests réalisés (`dig`, `nslookup`) ainsi que l’analyse complète via Wireshark ont confirmé le bon fonctionnement du service DNS.  

Le résolveur accepte désormais les requêtes des clients internes, tout en maintenant une politique de sécurité stricte  
(refus des requêtes externes non autorisées). Le service DNS est donc pleinement opérationnel et conforme aux besoins de l’entreprise.


