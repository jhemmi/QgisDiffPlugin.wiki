_**Qgis Diff Plugin Usage & installation**_

Here is the documentation of **Qgis Diff Plugin**
Diff Plugin for Qgis helps comparaison of data in a vector versus a text file. You verify which data miss the vector or the text file to be complete.
Le plugin Diff pour Qgis permet de comparer les informations d'un vecteur à celle d'un fichier texte. Il s'agit de vérifier quels éléments manquent à un vecteur ou à un fichier texte pour être complet.

**USAGE** Open your Qgis project and active the Diff menu from the extension Menu. In the Diff dialog,
* Choose one vector in the list (*1)
* Choose the vector's field you want to compare during the diff
* Choose the TextFile, you can modify your separator
* Choose the TextFile's field you want to compare
* Choose option "in vector but not in TextFile" or "in TextFile but not in vector"

To calculate the differences, choose OK and the list of differences will appear in the box under the boutons.
To hesitate, choose Cancel.

_Notes:
1 - When the list of vectors is empty or not up to date, activate the bouton "Refresh vectors"_


**Install** the plugin from  
* Qgis standard repository or 
* gitHub zip file - just extract Qgis Diff Plugin zip in $HOME/.qgis2/python/plugins
No specific python library required

**Version** 0.4 of Diff has been tested on Qgis 2.6 on Fedora & 2.8 on Windows 7)