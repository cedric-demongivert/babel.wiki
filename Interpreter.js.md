**Note :**

L'interpréteur fonctionne avec une pile d'états, à chaque fois que l'on appelle la fonction step, il dépile le premier état, et appelle une fonction appelée "step + nom_etat".

La pile est faite de noeuds suivant la norme de SpiderMonkey, voir l'article du wiki sur acorn.js.

La majorité du code est une surcouche des fonctions natives javascript : tableaux, entiers, etc...