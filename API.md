# Script

Un script est un morceau de code, parsé ou non.
L'objet script permet de définir le contenu de l'exercice, bloquer des lignes de code, valider un code syntaxiquement et tester l'arbre syntaxique.

## Constructeur
- _string_ **code** (optionel) :

Contenu initial du script.

- _string_ **language** (optionel) : 

Langage utilisé, pour l'instant uniquement "javascript".

## Méthodes
- _boolean_ **parse**(code) : 

Change le code du script et le parse.
Retourne true s'il n'y a pas d'erreurs syntaxiques.

- _boolean_ **parse**() : 

Reparse le code actuel du script.
Retourne true s'il n'y a pas d'erreurs syntaxiques.