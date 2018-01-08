Le portage vers la nouvelle version 3 de QGIS est l'occasion de reprendre des choix de codage, mais aussi d'apporter des évolutions à l'extension. Les évolutions sont présentées en 3 chapitres.

### Améliorations pour une analyse synthétique de la qualité des captures Physiocap

Trois nouvelles couches apparaissent : 
* les lignes brisées de points consécutifs nommés segment brisé
* les lignes droite de points consécutifs nommés segment brisé
* les points sans mesure sont des point GPS capturés sans mesure de DIAM et 
SARM.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
>>> Les lignes permettent de qualifier visuellement la précision de votre capture GPS. 

Lorsque les ligne droites sont parallèles et d'un écartement proche de l'écartement
prévu lors de capture (tous les 2 m par exemple).
 
Plus les lignes brisées varient autour de la ligne droite, plus la capture est 
imprécise. Si la ligne brisée chevauche les lignes droites de plusieurs rangs, il 
faut éviter de réaliser de l'interpolation parcellaire. Si des lignes sortent de la 
parcelle, la capture est très douteuse et ne doit pas être exploité sans correction.
     
>>> Les points sans mesure sont à priori sans végétation, mais peuvent aussi être lié à 
un arrêt de capture (STOP) ou à un capteur qui ne fonctionne pas (salissure, alignement 
défaillant). Si le monde était simple ce serait une carte des manquants. 
En fait ce métrique est simplement un excellent métrique de la qualité de vos 
captures. 

En bordure de parcelle, ces points sans mesure désignent les erreurs de contours 
(quand votre signal GPS est précis). 

A L'intérieur de la parcelle, une ligne ou une zone de points sans capture doit vous 
attirer vers un contrôle : il s'agit d'un passage sans vigne ? il s'agit du moment 
où le capteur Physiocap était colmaté ? c'est juste avant que vous repreniez 
votre alignement ? Si votre parcelle contient beaucoup de points sans mesures 
il faut peut être considérer vos capture comme invalide.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Plusieurs nouveaux champs sont extraits lors des opérations de filtrage des données : 
le % de points sans mesure, l'altitude relevé par le GPS et le densité de mesure par 
hectare. 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Ces métriques ont l’ambiguïté d'être d'excellents marqueurs de la qualité de vos 
captures mais de pouvoir aussi décrire des spécificités de votre parcelle...

>>> les points sans mesure sont des point GPS capturés sans mesure de DIAM et 
SARM. Ces points sont à priori sans végétation, mais peuvent aussi être lié à un 
arrêt de capture (STOP) ou à un capteur qui ne fonctionne pas (salissure, alignement 
défaillant). Si le monde était simple ce serait une carte des manquants. 
En fait ce métrique est simplement un excellent métrique de la qualité de vos 
captures. 

En bordure de parcelle, il désigne les erreurs de contours (quand votre signal GPS est 
précis). 

A L'intérieur de la parcelle, une ligne ou une zone de points sans capture doit vous 
attirer vers un contrôle : il s'agit d'un passage sans vigne ? il s'agit du moment 
où le capteur Physiocap était colmaté ? c'est juste avant que vous repreniez 
votre alignement ? Si votre parcelle contient beaucoup de points sans mesures 
il faut peut être considérer vos capture comme invalide.

>>> L'altitude donnée par le GPS est surtout indicative, mais si elle est stable, 
il est probable que la mesure GPS le soit aussi. Son apparition vous permet aussi de 
tester le module 3D de QGIS.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Rupture de compatibilité

Attention, ces nouveautés amènent une rupture de compatibilité pour les CSV ou shapefile 
créés avec l'extension en version 2.x. Le répertoire pour les fichiers textes devient "csv".
Le répertoire pour les shapefile devient "vecteur" (pour les formats non shapefile ? Spatialite).
Ce changement est décidé par votre choix dans l'onglet Params "Format version 3". 
Une fois ce choix réalisé, les données contiendront l'altitude et les répertoires sont modifiés.

### Ergonomie

Le paramétrage du calcul des isolignes était bloquant pour automatiser les interpolations 
car proposer des valeurs (min-max) spécifique à la situation. L'amélioration est basée : 

* sur un choix des 3 métriques à interpoler pas exemple "DIAM SARM BIOM" ou 
"DIAM NBSARMM2 BIOMGCEP"
* la possibilité de fixer des isolignes stables : votre min, la valeur du pas entre 
deux isolignes et votre max. L'extension calcule le nombre d'isolignes probables.
* il devient alors possible d’enchaîner l'interpolation de ces 3 métriques en un 
seul calcul Intra


### Modifications liées au portage ou à QGIS 3

Les templates (modèle de style de QGIS) livrés ont été renommés. Le choix d'un "répertoire utilisateur" pour gérer vos styles spécifique a évolué : il pointe maintenant sous chemin_local/project_templates/Physiocap3 au lieu de $USER/.qgis2/project_templates

Le fichier CSV des points avec les valeurs zéro est renommé de de POINT_0 en POINTS_ET_0

Saga version 2.3.1 est maintenant disponible sous Linux. 

