Voici les plateformes de tests (machines et version dans QGIS).

Contrairement à version 2 du plugin, nous demandons que l'installation QGIS 3 soit réalisée avec la distribution OSGeo.
Le plugin nécessite une version 3.0 de QGIS au minimum. Attention ce plugin n'est pas utilisable sous QGIS 2.
Merci d'attendre la sortie d'une version stable de QGIS 3 pour faire vos tests.

La version Physiocap 3 BETA inter 0.2 ne contient pas le module Intra.
Les améliorations arrivées avec Physiocap 3 sont décrites [dans évolutions apportées.](https://github.com/jhemmi/Physiocap3/wiki/Evolutions-apport%C3%A9es-avec-le-portage-vers-Physiocap-3)

*Liste des systèmes d'exploitation de tests du projet
  VERSION SYSTEME et QGIS 3              Points                Inter      Intra   Testeur
  >> Versions du Plugin testées          Brut/Filtré/0-Mesure  Diam/segment     Date du test

* Windows 10 et QGIS 3 (2.99.0-3)                                                 jhemmi.eu
  >> Physiocap 3 BETA inter 0.2 (QGIS)   603 / 446  / 157       446 / 6   Non     01/02/2018 OK Inter 
  >> Physiocap 3 BETA inter 0.2 (github) 603 / 446  / 157       446 / 6   Non     01/02/2018 OK templates initaux  
  >> Physiocap 3 BETA inter 0.1 (source) 651288/429351/203674 429351/5971 Non     28/01/2018 OK Test robustesse
  >> Physiocap 3 BETA inter 0.1 (source) 603 / 446  / 157       446 / 6   Non     28/01/2018 OK avec histo

* Ubuntu 17.10 et QGIS 3 (2.99.0)                                                 jhemmi.eu
  >> Physiocap 3 BETA inter 0.2 (source) 603 / 446  / 157       446 / 6   Non     01/02/2018 OK templates initaux  
  >> Physiocap 3 BETA inter 0.1 (source) 603 / 446  / 157       446 / 6   Non     27/01/2018 OK avec histo et détails vignoble


Comment retrouver les nombres de points Brut/Filtré/Sans Mesure : respectivement en montrant le nombre d'entité des couches Vitesse, Diametre et Pas de mesure
Pour Inter, détailler le nombre d'entité de la couche du diamètre demandé et le nombre de segment dans la couche Segment de votre contour.

Détails des outils dans QGIS 3 par plateforme de test
** Windows 10 1703 sous Intel N3700 1,60 GHz et 4 Gi Ram(64 bits)

** Ubuntu 17.10 artful 4.13.0-19 (64 bits)**

Version de QGIS 2.99.0-Master  

Révision du code 336995dc30

Compilé avec Qt 5.9.1

Compilé avec GDAL/OGR 2.2.1

Compilé avec GEOS 3.5.1-CAPI-1.9.1

Version du client PostgreSQL 9.6.6

Version de SpatiaLite 4.3.0a

Version de PROJ.4 : 493

Aucun test de QGIS 3 avec des machines 32 bits n'a été réalisé. 
