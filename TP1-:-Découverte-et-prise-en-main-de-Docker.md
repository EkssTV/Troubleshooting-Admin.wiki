Auteur : 
Matthieu Decreme

Date de réalisation :
04-02-26


## 1. Premier container

### 1.1. Hello World 

#### Explication personnel du déroulement de l'exécution de `docker run hello-world`
> * Aucune image 'hello-world' a été trouvée donc il télécharge celle-ci
> * J'ai donc une nouvelle image 'hello-world:lastest' 
> * L'exécution de la commande entraine la création d'un container via cette image
> * Et elle termine l'execute de ce container ! 

#### But
Le but de cette image et ce container est simplement fait pour se rendre compte si notre installation de docker fonctionne bien comme dit dans le message transmis 
<img width="1721" height="1062" alt="image" src="https://github.com/user-attachments/assets/e88dc2ec-4345-4f76-9d61-5fda5f19255b" />


### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 
`1238cdfe07a6`
2. Quel est son nom ?
`strange_mclaren`
3. Quel est son état ? 
`Exited (0) 3 minutes ago`
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  
`hello-world`
`Pulling from library/hello-world`
5. Quelle commande le container a-t-il exécuté? 
`"/hello"`
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 
<img width="1184" height="649" alt="image" src="https://github.com/user-attachments/assets/686909e6-7731-4cb6-9f4d-da84d45cfacb" />
<img width="864" height="571" alt="image" src="https://github.com/user-attachments/assets/17595d6a-2cbe-490a-a3e3-07afc3d56393" />

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 

<img width="1361" height="163" alt="image" src="https://github.com/user-attachments/assets/a538127f-c192-40af-ae00-743d59faa996" />

`Un container est donc le reflet de son image, une sorte d'instance d'une class `

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
<img width="1777" height="216" alt="image" src="https://github.com/user-attachments/assets/2fbd32e8-c2d8-410b-a750-cab8be0219e3" />
`Littéralement le même mais en plus joli`

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 
`docker image rm hello-world:latest`
> Il faut bien que plus aucun container ayant pour racine cette image existe

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
4. Avec quel utilisateur êtes-vous loggé? 
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
2.  Votre container a-t'il des **ports** ouverts?  


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python