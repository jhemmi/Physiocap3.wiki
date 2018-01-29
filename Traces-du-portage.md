Les traces du portage vers QGIS 3 et du Reste à Faire.

Le port de l'extension Physiocap vers QGIS 3 ne prévoit pas le support de deux versions pour QGIS 2 et QGIS 3 mais une nouvelle branche pour QGIS 3. La [version 1.8.3](https://github.com/jhemmi/QgisPhysiocapPlugin/releases/tag/1.8.3) de l'extension QGIS 2 restera une branche sans nouvelle évolution.
  
### Todo avant livraison V3.Beta_intra
* Mise au point appel Saga sous PC (et Linux ? abandon appel gdal)
* Paramétrage des appels Intra pour 3 métriques
* Vérifier le calcul des iso et raster détail si non demandé 

### Todo avant livraison V3.Beta_inter 0.5
* Reprendre calcul de distance dans segment (cf GPS) 
* Regarder les azimuts et longueur des segments inter
* Créer histogramme segment (nombre * longueur)
* 3D pour diam et altitude ou dérive
* à tester pyplot

### Todo
* Format memory puis geopackage
* Vérifier la génération des traductions à partir de fr (si ""tr("" conservation des accentuations)

### Trace console (bug ou avertissement)
? No translation for an empty SRS to PROJ.4 format)
? Error 6 quand Raster
? Raw cvs non fermé (voir shutil)
? resultat.txt non fermé (cas d'exception à trouver - affichage)

### RAF

Tester les "str(" devenus inutiles

Pour les nom de champs des moyennes : utilisation des alias avec shapefile (faire un qml par forme) https://georezo.net/forum/viewtopic.php?id=97172, non plutôt passé en geopackage

### Les imports
Vu qt5 QtWidgets Qgis

Vu les import stricts

Vu licences

Vu suppressions des les "u/" et autres

Vu log différenciables (complète, mini ou absente)

Vu Histogramme

Vu Segment Inter

Vu Rapatrier les qml en V3

Vu Test sur data volumineuse sous Windows (cf plateforme de test)

### Les API ou autres obsolètes

trUtf8 obsolète - remplacé par tr

QgsPoint en QgsPointXY

Polygon (**MultiPolygon**) sinon pas d'extent 

QsgMapLayerRegistry est inclus dans QgsProject

QgsDistance.setCRS 1 ou 2 parametres de création (diff windows et Linux)

layerName( to name(

WkbType suppression des Qgis.Wbk*

layer.iterItems disparu pointer vers la fonction de rechercher_layer_par_ID

Python 3 has_key devient in (Liste des attributs dans inter non complete)

Toutes les exceptions héritent de BaseException (et ont besoin d'un paramètre lors du raise)

Supprimer les warnings au démarrage de QGIS 3 :Physiocap3.py", line 39 ... cf utils ligne 166
			    plus d'import from osgeo import osr
OGR "Warning source de données invalide()". Traduction de GPS en L93 ne s'appuie puis sur OGR
 
### Les paramètres vers python3
Ln python3 python

Pointer vers install Q3 (set_env)

Pointer python vers python3 (cf buildins)

Install python3_pip

### Les outils
eric6 pour python 3

plugin builder

DOC API obsolete

**Mes notes**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Pour QGIS3
sudo apt install cmake
sudo apt install flex
sudo apt-get install bison ca-certificates cmake dh-python doxygen flex gdal-bin git graphviz grass-dev libexpat1-dev libfcgi-dev libgdal-dev libgeos-dev libgsl-dev libpq-dev libproj-dev libqca-qt5-2-dev libqca-qt5-2-plugins libqt5opengl5-dev libqt5scintilla2-dev libqt5sql5-sqlite libqt5svg5-dev libqt5webkit5-dev libqt5xmlpatterns5-dev libqwt-qt5-dev libspatialindex-dev libspatialite-dev libsqlite3-dev libsqlite3-mod-spatialite libzip-dev lighttpd locales ninja-build pkg-config poppler-utils pyqt5-dev pyqt5-dev-tools pyqt5.qsci-dev python3-all-dev python3-dev python3-future python3-gdal python3-mock python3-nose2 python3-psycopg2 python3-pyqt5 python3-pyqt5.qsci python3-pyqt5.qtsql python3-pyqt5.qtsvg python3-sip python3-sip-dev python3-termcolor python3-yaml qt5keychain-dev qtbase5-dev qtpositioning5-dev qtscript5-dev qttools5-dev qttools5-dev-tools spawn-fcgi txt2tags xauth xfonts-100dpi xfonts-75dpi xfonts-base xfonts-scalable xvfb cmake-curses-gui expect

ccmake dans build
make -j2 dans build
make install 
OK !

# Pour gdal 2.11
sudo add-apt-repository -y ppa:ubuntugis/ubuntugis-unstable
sudo apt update 
sudo apt upgrade # if you already have gdal 1.11 installed 
# on installe aussi pas mal de mise à jour libreoffice et thunderbird
#J'enleve pointeur vers ubuntugis après
# pour QT creator et designer et 
sudo apt-get install qtcreator
# Pour nose apt get install nose
NON sudo apt-get install nose mais 
sudo apt-get install python3-pip # pour Python3
#sudo apt install python-pip
pip install --upgrade pip
pip install nose
sudo apt-get install python3-coverage

# Matplotlib pour Physiocap 
sudo apt-get install python3-matplotlib
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ 


**.bashrc.sh**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# User specific aliases and functions
export PHY="/data/GIS/SCRIPT/QGIS/Physiocap3"
export S="/home/jean"
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:${S}/apps/lib/
alias jtest='clear; cd $PHY; make test clean'
alias jgo='cd $PHY; make derase deploy ; ${S}/apps/qgis/bin/qgis --nologo &
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**run-env.sh**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
 #!/bin/bash

#QGIS_PREFIX_PATH=/usr/local/qgis-2.0
QGIS_PREFIX_PATH=/home/jean/apps/qgis
if [ -n "$1" ]; then
    QGIS_PREFIX_PATH=$1
fi

echo ${QGIS_PREFIX_PATH}


export QGIS_PREFIX_PATH=${QGIS_PREFIX_PATH}
export QGIS_PATH=${QGIS_PREFIX_PATH}
export LD_LIBRARY_PATH=${QGIS_PREFIX_PATH}/lib
export PYTHONPATH=${QGIS_PREFIX_PATH}/share/qgis/python:${QGIS_PREFIX_PATH}/share/qgis/python/plugins:${PYTHONPATH}

echo "QGIS PATH: $QGIS_PREFIX_PATH"
export QGIS_DEBUG=0
export QGIS_LOG_FILE=/tmp/inasafe/realtime/logs/qgis.log

export PATH=${QGIS_PREFIX_PATH}/bin:$PATH


echo "This script is intended to be sourced to set up your shell to"
echo "use a QGIS 3.0 built in $QGIS_PREFIX_PATH"
echo
echo "To use it do:"
echo "source $BASH_SOURCE /your/optional/install/path"
echo
echo "Then use the make file supplied here e.g. make guitest"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~