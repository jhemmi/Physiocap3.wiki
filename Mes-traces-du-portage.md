Les traces du portage vers QGIS 3 et du Reste à Faire.

Le port de l'extension Physiocap vers QGIS 3 ne prévoit pas le support de deux versions pour QGIS 2 et QGIS 3 mais une nouvelle branche pour QGIS 3. La [version 1.8.3](https://github.com/jhemmi/QgisPhysiocapPlugin/releases/tag/1.8.3) de l'extension QGIS 2 sera une branche sans nouvelle évolution.
  
### Next Todo
* Traitement des exceptions (cf **BaseException**) - Cas saga bloquant sous linux Intra

? vérifier cas des multipolygon  : Polygon (**MultiPolygon**)  QgsWkbTypes.PolygonGeometry

? No translation for an empty SRS to PROJ.4 format)

? OGR "Warning source de données invalide()"

* Vérifier la génération des traductions à partir de fr (si ""tr("" conservation des accentuations)

### RAF

Tester les "str(" devenus inutiles

Finir de tester WKBType qui n'est plus dans Qgis mais dans QgsWkbTypes

Voir les warnings au démarrage de QGIS 3 :Physiocap3.py", line 39 ... cf utils ligne 166
			    from osgeo import osr

Pour les nom de champs des moyennes : utilisation des alias avec shapefile (faire un qml par forme) https://georezo.net/forum/viewtopic.php?id=97172

Renommer ou non en *3.py ?

### Les imports
VU qt5 QtWidgets Qgis

VU les import stricts

Vu licences

Vu suppressions des les "u/" et autres

### Les API ou autres obsolètes

trUtf8 obsolète - remplacé par tr

QgsPoint en QgsPointXY

QsgMapLayerRegistry est inclus dans QgsProject

layerName( to name(

WkbType suppression des Qgis.Wbk*

layer.iterItems disparu pointer vers la fonction de rechercher_layer_par_ID

Python 3 has_key devient in (Liste des attributs dans inter non complete)

Ajout d'extent dans inter pour zoomer sur shp polygone

### Les outils
Pointer vers install Q3 (set_env)
Pointer python vers python3 (cf buildins)
eric6 pour python 3
plugin builder
DOC API obsolete