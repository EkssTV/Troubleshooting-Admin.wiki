# <>

**Auteur:**  Matthieu Decreme
**Date :** 11-11-25

---

## 1. 🐞 Bug Report

Un bug report permet à l'utilisateur de documenter un problème afin que ceux qui s'occuperont de le résoudre disposent de suffisamment d'informations pour pouvoir reproduire le bug dans leur propre environnement de test.

### Informations à inclure :
- **Description du système** : OS, version, logiciel concerné, etc.
- **Circonstances du bug** : étapes pour reproduire, inputs utilisés.
- **Bug observé** : résultat obtenu vs résultat attendu.

---

## 2. 🔍 Collecte des symptômes

Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré. Pour cela, à vous d'utiliser les bons outils !

### Pour chaque outil utilisé :
- **Nom de l'outil**
- **Machine ou lien utilisé + paramètres**
- **Output attendu**
- **Output obtenu** (screenshot ou texte)
- **Analyse** : comparaison entre output attendu et obtenu + interprétation

### 🧰 Liste des outils recommandés :
#### Obligatoires :
- Wireshark
- netstat
- logs du/des services concernés

#### Optionnels selon le cas :
- ping  
- traceroute  
- `ip a`  
- `dig` / `nslookup`  
- affichage de fichiers systèmes  
- nmap  
- ...

> **Note :** À ce stade, n'examinez pas encore les fichiers de configuration. Vos déductions vous guideront vers les bons endroits à inspecter.

---

## 3. 🧠 Identification et description du problème

Sur base des indices récoltés, formulez une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.

### Exemple fictif :
> Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.  
> Indice : mon fils a du chocolat sur le visage  
> **Hypothèse** : mon fils a mangé le chocolat.

Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  
➡️ **Vérifiez maintenant dans les fichiers de configuration si elle est correcte.**

---

## 4. 🛠️ Proposition de solution

Une fois le problème identifié, il faut le corriger.

### À inclure :
- **Explication des changements effectués**
- **Validation de la résolution** :
  - Commandes utilisées pour prouver que le bug est résolu
  - Preuve visuelle (screenshot ou output)

