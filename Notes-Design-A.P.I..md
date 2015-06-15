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

## $Node
Noeud de l'arbre syntaxique (wrapper) permet de récupérer des données.

## $Editor
IDE