_**Qgis Diff Extension Utilisation & installation**_

Voici la documentation de l'**Extension Diff Pour Qgis**
L'extension Diff pour Qgis permet de comparer les informations d'un vecteur à celle d'un fichier texte. Il s'agit de vérifier quels éléments manquent à un vecteur ou à un fichier texte pour être complet.

**Installation** l'extension depuis  
* le dépôt standard Qgis   
* gitHub zip file - extraire Qgis Diff Plugin zip dans $HOME/.qgis2/python/plugins. Renommer le nouveau répertoire en Diff.
Aucun library python n'est requise.

**Utilisation** Ouvrir votre projet Qgis & activer Diff menu depuis l'extension Menu. Dans le dialogue Diff :
* Choisir un vecteur dans la liste (*1)
* Choisir un champs du vecteur que vous voulez comparer pendant le Diff.
* Choisir le fichier texte, vous pouvez modifier votre séparateur
* Choisir un champs du fichier texte que vous voulez comparer
* Choisir l'option "dans le vecteur mais pas dans le fichier texte" ou "dans le fichier texte mais pas dans le vecteur"

Pour calculer les différence, cliquez sur OK et la liste des différences apparaît dans la boite sous les boutons.
Pour hésiter, choisir Cancel.


_Notes:
1 - Si la liste des vecteurs est vide ou non à jour, activer le bouton "Rafraîchir vecteurs"_


**Version** 0.4 de Diff a été testé sous Qgis 2.6 & Fedora mais aussi sous 2.8 & Windows 7.