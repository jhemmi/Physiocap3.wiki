Les traces du portage vers QGIS 3 et du Reste à Faire.

Le port de l'extension Physiocap vers QGIS 3 ne prévoit pas le support de deux versions pour QGIS 2 et QGIS 3 mais une nouvelle branche pour QGIS 3. La [version 1.8.3](https://github.com/jhemmi/QgisPhysiocapPlugin/releases/tag/1.8.3) de l'extension QGIS 2 sera une branche sans nouvelle évolution.
  
### TODO NOW
Compilation ressource.rc
Renommer tous avec licence et import en *3.py

### RAF
Plus tard
Fusion des Metadata 3 et 1.8.3
Vérifier la génération des traductions à partir de fr (tr conservation des accentuations)

### Les imports
VU qt5 QtWidgets Qgis

### API obsolètes
trUtf8 obsolète - remplacé par tr

### Les outils
eric6 pour python 3

plugin builder