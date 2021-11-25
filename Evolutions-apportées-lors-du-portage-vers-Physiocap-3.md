Le portage vers la nouvelle version 3 de QGIS est l'occasion de reprendre des choix de codage, mais aussi d'apporter des évolutions à l'extension.

### Améliorations pour une analyse synthétique de la qualité des captures Physiocap

Trois nouvelles couches apparaissent : 
* les "Points sans mesure" sont des points GPS capturés sans mesure ni de DIAM, 
ni de SARM.
* les lignes brisées de points consécutifs & cohérents sont nommées "Segment brisé".
* les lignes droites de points consécutifs & cohérents nommés "Segment".
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
>>> Ces deux lignes sont calculées lors du filtrage de données. Elles permettent de 
qualifier visuellement la précision de votre capture GPS. 

On fabrique des ensembles de points cohérents en scrutant la vitesse et la dérive. 
On conserve uniquement les points dont la vitesse d'acquisition est supérieure 
à 2,5 km/h. 
La dérive est l'écart entre la position d'un point avec celle du point précédent.
Une dérive de plus de 30% est considéré comme suspecte. 

Lorsque les lignes droites sont parallèles et d'un écartement proche de l'écartement
prévu lors de capture (tous les 2 m par exemple), la capture est propre. 
Si les lignes brisées varient autour de la ligne droite, la capture est 
imprécise. Si la ligne brisée chevauche les lignes droites de plusieurs rangs, il 
faut éviter de réaliser une interpolation parcellaire. Si des lignes sortent de la 
parcelle, la capture est très douteuse et ne doit pas être exploité sans correction.
     
>>> Les points sans mesure pourraient à priori indiquer les zones sans végétation, 
mais elle dépende de la vitesse de passage. Ils peuvent aussi être liés à un arrêt 
de capture (STOP) ou à un capteur qui ne fonctionne pas (salissure, alignement
défaillant). La thématique de cette couche vous indique en vert les points sans 
mesures liés à un arrêt et en rouge les points sans mesures suspects (manquant ou 
capteur en erreur).   
Si le monde viticole était simple, ce serait une carte des manquants. 
En fait, ce nouveau métrique est simplement un excellent métrique de la qualité de 
vos captures qu'il faut relier à votre connaissance des manquants.

En bordure de parcelle, les points rouges sans mesure dessinent votre contour si votre
signal GPS est précis. 

A L'intérieur de la parcelle, une ligne ou une zone de points sans capture doit  
attirer votre attention : il s'agit d'un passage sans vigne ? il s'agit du moment 
où le capteur Physiocap était colmaté ? vous avez dû régler votre alignement ? 
Si votre parcelle contient beaucoup de points sans mesures, il faut peut être 
considérer votre capture comme invalides.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Plusieurs nouveaux champs sont extraits lors des opérations de filtrage des données : 
le % de points sans mesure, l'altitude relevé par le GPS, la surface et le densité de 
mesures par hectare qui permettent d'indiquer un taux de couverture de vos mesures Physiocap. 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Ces deux premiers métriques ont l’ambiguïté d'être d'excellents marqueurs de la 
qualité de vos captures mais de pouvoir aussi décrire des spécificités de votre 
parcelle...

>>> le % de points sans mesure est un indicateur du taux de manquant ou de la 
qualité de votre capture.

>>> L'altitude donnée par le GPS est surtout indicative, mais si elle est stable, 
il est probable que la mesure GPS le soit aussi. L'écart d'altitude est corrélé 
avec le dénivelé de la parcelle (2*écart = le dénivelé).   

Les deux derniers métriques (surface et densité de points capturés par Physiocap) 
sont des indicateurs de la pertinence de vos captures. 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Pas de rupture de compatibilité, mais changements lors du passage à la Version 3 

Attention, ces nouveautés amènent une rupture de compatibilité pour les CSV ou shapefile 
créés avec l'extension en version 2.x. Le répertoire pour les fichiers textes devient "csv".
Le répertoire pour les shapefile devient "vecteur".
Ce changement est piloté par le choix utilisateur dans l'onglet Params "Format version 3". 
Une fois ce choix réalisé, les données contiendront l'altitude ainsi que les nouveaux 
métriques et les répertoires sont modifiés. Ce choix pilote aussi le passage à des vecteurs
de type 3D.
En format version 2 les nouveaux attributs et couches ne sont pas disponibles, par contre
les traitements tournent toujours.

Les notions de cépage et mode de taille peu utiles **disparaissent de l'extension**. 
L'utilisateur peut réaliser des projets Physiocap différents avec des contours par cépage
ou par mode de taille si il veut réaliser des analyses différentes. 

_L'attribut DIAM pourrait devenir SECTION (si un groupe d'utilisateurs le demande)._

### Ergonomie

Le paramétrage du calcul des isolignes était bloquant pour automatiser les interpolations 
car le traitement propose des valeurs (min-max) spécifique à la situation. L'amélioration est basée : 

* sur un choix des 3 métriques à interpoler pas exemple "DIAM SARM BIOM" ou 
"DIAM NBSARMM2 BIOMGCEP"

* la possibilité de fixer des isolignes stables : votre min, la valeur du pas entre 
deux isolignes et votre max. L'extension calcule le nombre d'isolignes probables.

Il devient possible d’enchaîner l'interpolation de ces 3 métriques en un 
seul calcul Intra

Les templates (modèle de style de QGIS) livrés ont été renommés. Le choix d'un "répertoire 
utilisateur" pour gérer vos styles spécifique a évolué : il pointe maintenant 
sous chemin_local/project_templates/Physiocap3 au lieu de $USER/.qgis2/project_templates

Le fichier CSV des points ainsi que le shapefile de points est nommé POINT_SANS_0.
Pour les points avec les valeurs zéro sont nommés POINT_0_SEUL en POINTS_AVEC_0

### Mode expert
Certains paramétrages sont accessible dans un mode Expert réservé aux contributeurs de l'extension. Les non contributeurs ne peuvent pas modifier ces paramètres.

L'accès à ses propres style de couches.

Les traces sont dorénavant paramétrables en 3 modes:
* Traces complètes est le mode verbeux (mais ralenti pour des cas de nombreuses parcelles)
* Trace minimales est un compromis
* Pas de traces est complètement muet (mais le plus rapide pour vos traitement de masse).

Le paramétrage du calcul des segments.

Avec la version 3.4.0, apparaît la possibilité d'utiliser Géopackage pour le module Filtrer. Cette option n'est pas disponible pour Inter et Intra. 

### Utilisation de la 3D de QGIS3

Pour faire de 3D sur une couche, il faut définir quel attribut rentre dans la composante Z des vecteurs de points. Les vecteurs de points deviennent des 2.5D. Les choix actuels sont :
- DIAM (Diamètre moyen) pour les POINTS_SANS_0
- DERIVE pour les POINTS_AVEC_0
- VITESSE pour les POINTS_0_SEUL 

Avec 3.4.0, les vecteurs points deviennent des 3D avec l'altitude en M et les même choix en Z.
 
L'extension voit apparaître des thématiques 3D pour visualiser en 3D ces attributs. Elles ne sont pas choisies par défaut. La visualisation 2D reste le défaut.

### Modifications liées au portage ou à QGIS 3
Les paragraphe _en italique_ ne sont encore pas réalisés.

_Création d'un shapefile de point utilisant le filtre des segments (mode expert)_

_Le format de données GeoPackage pourrait remplacer le shapefile et permettre de transporter 
l'ensemble les données d'un projet Physiocap._ 
La longueur des attributs deviendrait libre (reste à définir si AVERAGE_DIAM est meilleur que MOYENNE_DIAMETRE, MEDIANE_DIAMETRE, ECART_DIAMETRE).

Un histogramme des vitesses brutes apparaît pour vérifier la cohérence des acquisitions.

Saga version 2.3.1 est maintenant disponible sous Linux et SAGA 2.3.2 présent et Windows. C'est deux versions sont compatibles.

Le choix de GDAL est disponible sous Windows et Linux depuis 3.1.0. Il permet d'interpoler en tenant compte non pas d'un rayon de points proches, mais d'une ellipse (dont la partie large est paramétrable et orienter perpendiculairement au rang de vigne). On peut ainsi interpoler en tenant compte des rangs voisins (en particulier dans le cas de passage tous les 4 mètres ou d'interrang supérieur à 2 ).
