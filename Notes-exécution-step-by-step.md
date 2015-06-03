Pour tester par ligne, chaque noeud sauvegarde sa position dans le script : 
Tant que la ligne ne change pas -> on continue d'éxécuter

Pour stopper en fonction du noeud actuel, l'arbre sauvegarde les boucles, les appels de fonctions etc : 
Tant que type de node authorisé -> on continue d'éxécuter (voir variable stateStack)

Penser a mettre un garde fou pour les boucles infinies.