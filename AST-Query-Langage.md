# AST Query Langage

Ce papier à pour objectif de présenter le langage de requête sur l'arbre syntaxique. Ce langage permet de rechercher des noeuds, et de valider la structure d'un code syntaxiquement valide.

## Rechercher des noeuds

Une requête démare toujours par le token **root**, représentant la racine de l'arbre. 

### Les types de noeuds récupérables 

Voici une liste des noeuds récupérables : 

- **function**
- **statement**
- **dowhile**
- **for**
- **forin**
- **while**
- **return**
- **if**
- **declaration**
- **program**
- **with**

### Rechercher des fonctions

Il est possible de rechercher plus finement des fonctions : 

- ** function ** : Récupère toutes les fonctions.

- ** function ** _identifier_ : Récupère une fonction ayant un nom particulier.

### Récupérer un noeud dans les fils directs

Il est possible de rechercher parmis les éléments appartenant au premier niveau d'enfant d'un noeud de l'arbre grâce à l'opérateur '.'

- _nodeA_ **.** _nodeB_

Recherchera les noeuds B fils direct du noeud A

### Récupérer un noeud appartenant à tous les fils 

Il est aussi possible de rechercher parmis TOUS les enfants direct, ou indirect d'un noeud de l'abre grâce à l'opérateur '>' (Enfant d'un enfant d'un enfant d'un enfant direct par exemple)

- _nodeA_ **>** _nodeB_

Recherchera les noeuds B fils direct ou indirect du noeud A

### Requête complexes

Créer des combinaisons des opérateurs décris précédemment permet de créer une requête complexe, celle-ci va s'exécuter de gauche à droite de la manière suivante : 

- Récupère les éléments validant la sous requête la plus à gauche.
- Récupère la concaténation des éléments validant le membre droit.

Par exemple la requête : 

_root_ **.** _function plopl_ **>** _if_

S'exécutera de la manière suivante : 

- Récupère la racine
- Cherche les fonctions plopl fils direct de la racine
- Parmis les fonctions plopl trouvés cherche tous les noeuds if fils direct ou indirect
- Retourne l'ensemble des noeuds if trouvé

### Concaténer le résultat de plusieurs requêtes

Pour récupérer les résultat de différentes requêtes, il suffit de les séparés par des virgules. Par exemple la requête suivante :

_root_ **.** _function a_**,** _root_ **.** _function b_

Retournera la fonction a et la fonction b, filles direct de la racine de l'arbre.

### Récupérer des noeuds qui valide une sous requête

Il est possible de récupérer des noeuds **qui valide** une sous requête.

Par exemple : 

_root_ **.** _function_ **with** { _root_ **>** _if_ }

Retournera toutes les fonctions directes ayant un if dans leur définition, alors que : 

_root_ **.** _function_ **>** _if_

Retournera tous les if appartenant à la définition d'une fonction directe.

Les deux opérateurs disponibles sont : 

- **with** { _sous requête_ }
- **not with** { _sous requête_ }

### Validation et gestion des erreurs

A chaque étape d'une requête il est possible de définir des messages d'erreurs avec _[error:"message']_ et _[named:identifier]_

Par exemple : 

_root_ **>** _function_ [error:"Il n'existe pas de fonction dans le programme"] [named:noFunctions]

Lèvera une erreur noFunctions avec le message "Il n'existe pas de fonction dans le programme" si la requête est utilisée pour **valider** un programme ne possèdant pas de définition de fonction.





