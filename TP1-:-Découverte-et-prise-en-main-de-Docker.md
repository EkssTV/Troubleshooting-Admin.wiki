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
> L'option `i` ajoute le fait de d'attendre les entrées clavier se qui est donc indispensable pour un shell

> L'option `t` ajoute la capacité a avoir un affichage "humain" et d'émuler un vrai terminal 

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
`bash`
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
> `PID : 1 => Bash`
> `PID : 11 => ps`

4. Avec quel utilisateur êtes-vous loggé? 
`root`
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 
<img width="1290" height="429" alt="image" src="https://github.com/user-attachments/assets/37ec56fb-eda1-419d-a2bf-397a9c0aa85c" />
<img width="1357" height="393" alt="image" src="https://github.com/user-attachments/assets/f517355a-235a-4c09-884a-c06e43ec9a53" />

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
<img width="1336" height="516" alt="image" src="https://github.com/user-attachments/assets/b7ece5a3-6a26-4226-9a99-5e4155a39b03" />
`172.17.0.3/16`
`127.0.0.1/8 (loopback)`
2.  Votre container a-t'il des **ports** ouverts?  

`Non`

### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
> Je crée un container sur base de l'image officielle "nginx" qui est un serveur web avec ses dépendances installées. 
> Le serveur écoute bien sur le port 80 du container mais donc pas accessible depuis le pc hôte donc une crée une redirection de port "publication de port".

> Apres avoir relancé et utiliser la publication de port :

<img width="2679" height="132" alt="image" src="https://github.com/user-attachments/assets/51314420-0d9e-4c80-a27c-3e5d4cffd606" />

`Mon port 80 est bien redirigé par Docker : Windows écoute sur le port 80 et l’envoie directement vers le port 80 de mon conteneur Nginx.`

## 3. Construire des images

### 3.1. Figer un container 
> Apres avoir modifié un container nginx, j'ai crée une image sur celle ci donc maintenant mon image a les modifications et sert de template pour crée un container avec les caractéristiques que j'ai implémenté précédement

### 3.2. Créer une image sur base d'un Dockerfile
> J'ai donc crée un fichier avec des instructions pour la création de l'image 
```FROM nginx:latest
RUN apt update
RUN apt install -y nano net-tools
RUN apt install -y nano iproute2
RUN apt install -y nano iputils-ping
COPY index.html /usr/share/nginx/html
```
> Ensuite j'ai donc lancé la construction de l'image avec ce Dockerfile
<img width="1344" height="46" alt="image" src="https://github.com/user-attachments/assets/4818c3f3-d170-4992-9c30-9841956b0d97" />
> Après avoir crée mon image je vais donc vérifier ci elle a fonctionné en créant un conteneur  depuis cette image
<img width="1255" height="78" alt="image" src="https://github.com/user-attachments/assets/d1af409f-c87a-490d-b13c-9efd0f3fc240" />
> Et tout va bien ! 

## Exercices récapitulatifs

### 4.1. Démarrer un serveur Web Apache

> J'ai donc crée un dockerfile en choisissant httpd:2.4 un des plus connu 
```
FROM httpd:2.4
RUN apt update
COPY index.html /usr/local/apache2/htdocs/
```  
> Ensuite j'ai crée l'image avec ceci et crée le container .
<img width="1711" height="705" alt="image" src="https://github.com/user-attachments/assets/e2ab9f3b-484b-4fcb-80aa-6800dd4095cb" />
<img width="1495" height="74" alt="image" src="https://github.com/user-attachments/assets/8865414a-5366-4ca9-922e-e1650ca644b6" />

> Tout a donc fonctionné et j'ai eu accès a mon index.html via mon port 80
> J'ai pas reussi a faire fonctionner deux VirtualHost

### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python