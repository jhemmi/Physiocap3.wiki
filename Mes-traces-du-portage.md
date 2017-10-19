Les traces du portage vers QGIS 3 et du Reste à Faire.

Le port de l'extension Physiocap vers QGIS 3 ne prévoit pas le support de deux versions pour QGIS 2 et QGIS 3 mais une nouvelle branche pour QGIS 3. La [version 1.8.3](https://github.com/jhemmi/QgisPhysiocapPlugin/releases/tag/1.8.3) de l'extension QGIS 2 sera une branche sans nouvelle évolution.
  
### Todo NOW
* Finir de soigne WKBType qui n'est plus dans Qgis mais dans QgsWkbTypes
* Voir les warnings au démarrage de QGIS 3 :Physiocap3.py", line 39 ... cf utils ligne 166
			    from osgeo import osr

### RAF
Voir les "u/" et "str(" devenus inutiles

Renommer ou non en *3.py ?
Vérifier la génération des traductions à partir de fr (si ""tr("" conservation des accentuations)

### Les imports
VU qt5 QtWidgets Qgis
VU les import stricts
Vu licences

### Api obsolètes
trUtf8 obsolète - remplacé par tr

### Les outils
eric6 pour python 3

plugin builder