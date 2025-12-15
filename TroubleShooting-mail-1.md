# <Troubleshooting DNS>

**Auteur :**  Matthieu Decreme

**Date :** 15-12-25

**Situation :** mail 1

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
    - Gère les services mails du domaine 

### Circonstances du bug
Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.  

### Bug observé
- **Résultat obtenu :**  
  Les postes de travail parviennent à consulter leur boîte mail mais n'arrivent pas à envoyer de mail.
- **Résultat attendu :**  
  Tous les postes de travail devraient pouvoir accéder au service mail pour consulter leurs emails et en envoyer

---

## 2. Collecte des symptômes


###  Analyse des logs du résolveur 
#### Outil utilisé
- **Nom de l’outil :** Mutt 
- **Machine utilisée :** Poste de travail– Directeur (`DHCP`) => utilisateur tutu
- **Output attendu :**  
  Le mail écrit par toto@woodytoys.lab pour tutu@woodytoys.lab est envoyé et reçu par le serveur mail. Pour ensuite être lu par tutu@woodytoys.lab
- **Output obtenu :**  
   Le mail écrit par toto@woodytoys.lab pour tutu@woodytoys.lab n'est pas envoyé

> <img width="962" height="570" alt="image" src="https://github.com/user-attachments/assets/6b52ae98-6d09-4c77-92c6-bc865360eda1" />

>> Exemple de refus d'envoi

> <img width="1676" height="418" alt="image" src="https://github.com/user-attachments/assets/0b29aed8-852f-4b89-99f2-0ea687a2096f" />
> <img width="1057" height="703" alt="image" src="https://github.com/user-attachments/assets/7bcf3102-2ef7-464c-9d2c-3a7d993c2b3d" />

>> Résultats du transfert du mail (Wireshark)

> <img width="2664" height="707" alt="Capture d&#39;écran 2025-12-15 112510" src="https://github.com/user-attachments/assets/4719769e-416c-4a15-b1e6-de3933ef4ed2" />

>> Résultats des logs de dovecot

> <img width="2610" height="126" alt="Capture d&#39;écran 2025-12-15 112807" src="https://github.com/user-attachments/assets/e3b050be-49cd-46ab-98a3-a740f7757874" />

>> Résultats des logs de postfix

> <img width="1023" height="225" alt="image" src="https://github.com/user-attachments/assets/9b0dc7f7-31ca-48b9-8876-d2c1acdd7ee1" />

>> Résultats des écoutes du serveur

#### Observations :
1. Les postes de travail parviennent à consulter leurs boîtes respectives via le protocole IMAP sans difficulté.  
2. Les requêtes SMTP de type `RCPT TO:` sont systématiquement refusées par le serveur.  
   Exemple :  
   ```
   554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied;
   ```
3. Les logs de Dovecot ne révèlent aucune anomalie :  
   - Connexion établie  
   - Authentification réussie  
   - Ouverture de session  
   - Déconnexion propre  
4. Les logs de Postfix confirment le rejet du destinataire lors de l’échange SMTP, immédiatement après la commande `RCPT TO`.  


#### Analyse :
Les symptômes indiquent que la lecture des boîtes mail via IMAP fonctionne correctement :  
- La connexion au serveur est établie sans problème.  
- Les utilisateurs sont bien présents et authentifiés sur le serveur de messagerie.  

En revanche, l’échange SMTP échoue systématiquement lors de la commande `RCPT TO`, avec un rejet du destinataire.  
Cela met en évidence que la partie **réception et traitement des destinataires SMTP** est bloquée, malgré une authentification et une connexion réussies côté IMAP.

---

## 3. Identification et description du problème

### Bug identifié :
Le protocole **SMTP** rejette systématiquement les destinataires lors de l’envoi de mails.

### Indice :
- Les logs de **Postfix** montrent un refus dès l’arrivée de la commande `RCPT TO:`.  
  Exemple :  
  ```
  554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied;
  ```

### Hypothèse : 
Le serveur applique une politique de filtrage trop restrictive :  
-  La configuration des réseaux acceptés sont erronés.

---

## 4. Proposition de solution

### Explication des changements effectués

#### Avant modification

<img width="691" height="460" alt="image" src="https://github.com/user-attachments/assets/b068fa62-070c-44ed-802f-682230392485" />

> **Configuration du service postfix avant modification :**  
> - Les réseaux autorisés n’étaient pas en accord avec le réseau interne (`192.168.0.0/24`).  
> - La configuration n’acceptait que les adresses provenant de `182.168.0.0/24`, son localhost (`127.0.0.1`) et refusait toutes les autres.

---

#### Après modification
<img width="779" height="526" alt="image" src="https://github.com/user-attachments/assets/9bc215c5-2e0b-45d2-8d9b-8b40b0a9208d" />

> **Configuration du service postfix après modification :**  
> - Les réseaux autorisés sont désormais alignés avec le réseau interne (`192.168.0.0/24`).  
> - La configuration accepte uniquement les adresses provenant de `192.168.0.0/24` et de l’adresse localhost (`127.0.0.1`).  
> - Tous les autres réseaux externes sont refusés, garantissant sécurité et cohérence avec l’infrastructure.

### Validation de la résolution

#### Étapes de vérification
- **Redémarrage du postfix** : le service postfix a été relancé pour appliquer la nouvelle configuration.  
- **Envoi d'email** :  
  <img width="817" height="577" alt="Capture d&#39;écran 2025-12-15 123529" src="https://github.com/user-attachments/assets/8f21e400-736b-4c57-a307-8c73d7f3a633" />

  > L'envoi de l'email a bien été effectué
- **Observation des logs de postfix** :  
  
<img width="1735" height="90" alt="Capture d&#39;écran 2025-12-15 124511" src="https://github.com/user-attachments/assets/c6e883e7-e9b3-45c5-8c27-10f6d809fa5b" />

  > Les logs montrent bien un échange fonctionnel

- **Analyse complète via Wireshark** :  
   
<img width="1641" height="403" alt="Capture d&#39;écran 2025-12-15 123802" src="https://github.com/user-attachments/assets/6127b40f-70a8-4cef-ab03-178645539437" />

  > L’échange montre la démarche complète d'envoi d'un email sans erreur

## Conclusion


L’incident rencontré sur le service mail de l’entreprise **WoodyToys** provenait d’une configuration incorrecte de Postfix, où les réseaux autorisés ne correspondaient pas au plan d’adressage interne.  

Cette erreur entraînait le rejet systématique des destinataires lors des échanges SMTP (`RCPT TO`), malgré un fonctionnement normal du service IMAP.  

Après correction de la directive `mynetworks` afin d’aligner les adresses autorisées avec le réseau interne (`192.168.0.0/24`), les tests ont confirmé :  
- L’envoi et la réception des emails fonctionnent désormais correctement.  
- Les logs Postfix et Dovecot ne montrent plus d’anomalie.  
- La sécurité reste assurée, puisque seuls les hôtes internes et localhost sont autorisés à relayer du courrier.  


