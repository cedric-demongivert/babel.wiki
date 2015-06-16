# Introduction

Notez ici les idées de design, schémas, UML pour l'API à développer.

# Objets

## $Code
Techniquement le code brut, produit par un éditeur sous forme de chaîne de caractère.

## $Script
Le script est le code parsé, dans la plupart des cas valide.

Il n'y a pas de notion d'exécution dans un objet Script mais la capacité de valider / parcourir l'arbre syntaxique.
Il est de plus possible de créer des sessions d’exécution depuis un script.

### Constructeur
Pas de constructeur, objet à usage multiple.

### Méthodes
- **$parse**($code) : 

Parse du code, remonte une erreur en cas de problème, permet de produire l'abre syntaxique.

- **$root**() : 

Récupérer le rootNode de l'AST, undefined si l'AST n'existe pas.

- **$find**(query) : 

Trouver des noeuds dans l'AST, utilise le langage de requête.

- **$validate**(query) : 

Valider la topologie du script, depuis une requête. 

- **$createSession**() : 

Créer un nouvel objet $ExecutionSession.

### Attributs
- **$Code** : 

Code du script sous forme de chaîne.

- **$$AST** : 

Arbre syntaxique (privé), créé par la méthode _Acorn.parse_.

## $ExecutionSession
Une session d'éxécution c'est un interpréteur, bref, un arbre syntaxique, un scope, et c'est partit pour un tour. Dans la pratique, les plugins de visualisation de la pile et des valeurs du scope devrait ce brancher sur un objet ExecutionSession.

### Constructeur

- **$script** :

Script rattaché à la session.

### Méthodes 
- **$step**() : 

Passer à l'étape d'exécution suivante.

- **$run**() : 

Finir l'exécution du programme à tout prix.

- **$runWhile**(callback) : 

Continue l'exécution jusqu'à un certain point (callback).

- **$isStart**() : 

L'exécution à commencé.

- **$isFinish**() : 

L'exécution est terminée.

- **$prepare**() : 

Exécute le script jusqu'à l'avant dernier appel, pour permettre des exécutions supplémentaires
(notamment pour les tests unitaires)

- **$call**(functionName, ...args) : 

Appelle une fonction du script, de préférence après un appel à _$prepare_.

- **$scope**() : 

Retourne le scope actuel.

### Attributs
- **$$acorn** : 

(privé) Objet Acorn.JS (interpréteur)

- **$script** : 

Script associé à la session

## $Node
Noeud de l'arbre syntaxique (wrapper) permet de récupérer des données.

### Constructeur
- **node** : 

Noeud acorn wrappé.

### Méthodes
- **$childs**() : 

Retourne la liste des enfants.

- **$is**(str) : 

Vérifie si le noeud est d'un type particulier.

- **$hasChild**() : 

Vérifie si le noeud possède des enfants.

- **$each**(callback) : 

Parcourt de la liste des enfants.

- **$childsCount**() :

Retourne le nombre d'enfants.

- **$child**(index) : 

Retourne un enfant particulier.

### Attributs 
- **$$node** : 

Noeud acorn.

- **$parent** : 

Node parent si renseigné.

## $Editor
IDE

## $Exercice

Exercice en général, cet objet permet d'attacher des tests unitaires, des vérifications structurelles, etc...

### Méthodes
- **$addUnitTest**(callback) : 

Ajouter un test unitaire à l'exercice.

- **$addStructureTest**(query) : 

Ajoute un test structurel.

- **$setBaseCode**($code) : 

Code par défaut.

- **$addLockedLine**(number) : 

Lock une ligne.

## $UnitTest

Test unitaire, c'est une fonction qui retourne vrai / faux et qui est exécutée avec un objet contenant les bibliothèques de l'API par défaut.