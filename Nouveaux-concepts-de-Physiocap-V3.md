Physiocap V3 apporte de nouvelles couches et de nouveaux attributs pour aider à l'analyse des données et de leurs qualités.

## Deux nouvelles couches de segments

Physiocap 3 apporte la nouvelle notion de segments de points qui se suivent en restant cohérents. Ces segments permettent de visualiser et d'analyser la qualité de l'acquisition GPS. 

> Par contre, les filtres pour nettoyer les points bruts restent inchangé et n'utilisent pas les seuils pour les segments. Ce sont les points filtrés qui servent au calcul pour les moyennes Inter et les interpolations Intra. 

Deux types de segments sont créés: 
* le "segment brisé" conserve la position GPS capturée de chaque point. Il permet de visualiser la précision du GPS. En particulier, on peut matérialiser un manque de précision par des chevauchements de segments brisés. Dans ce cas, faire très attention à l'interpolation et au conclusion que l'on apporte. 
* le "segment" tire un trait unique pour matérialiser le passage moyen. Cette visualisation n'est pas la réalité de votre capture GPS, mais elle représente le rang. Elle permet de comparer des azimuths (orientation des rangs), matérialiser la plage de temps, vérifier la continuité et la cohérence des points capturés, Si ces segments sont longs et bien parallèles, la capture GPS est de qualité, l'interpolation aura du sens.

## Description des seuils utilisés pour créer les segments de points contigus et cohérents 

Quatre seuils sont utilisés pour créer les segments. Les deux premiers sont des minima et les deux derniers des maxima
- les points cohérents ont une vitesse supérieure à une "Vitesse minimale". Les arrets, passages en tournières, pannes sont ainsi isolés et considérés comme non cohérents pour l'analyse.
- le segment reste contigu car il garde un nombre de points supérieur au "Nombre minimum de points". On évite de garder des segments très courts (un point correspond à une seconde) : le segment est toujours une séquence de capture visualisable.
- la position de chaque point est comparée à une position théorique (calculée à partir de la vitesse donnée par le GPS du point précédent). Le pourcentage de dérive est la distance en % entre le nouveau point réel et la position théorique attendue. Le dépassement de "la dérive maximale" indique le début d'une déviation de la capture GPS. Ces points ne sont pas conservés dans le segment cohérent.
- le point est considéré cohérent quand la valeur de précision d'altitude (pdop : un indicateur de qualité de la mesure GPS) est inférieur au maximum. On identifie ainsi le début des déviations de la capture GPS.
Ces deux derniers découpages de segment permettent d'écarter les points dont la valeur GPS est douteuse. Les informations de "distance au point précédent" et "% de dérive" sont stockés dans les vecteurs de points (shapefile) dans deux nouveaux attributs (DISTANCE et DERIVE). On peut ainsi retrouver et repérer les captures incohérentes (dans les tables d'attributs ou par superposition des points et des segments : les points qui ne sont pas sur les segments sont incohérents ou non contigus)
Astuce : ne modifier les seuils que si vous en avez une réelle compréhension. Comparez dans les vecteurs de points les valeurs de ces nouveaux attributs dans deux cas de capture (bonne qualité et dérive GPS avérée) est un préalable pour maîtriser ces attributs.

Astuce : la superposition des segments et des segments brisés permet de qualifier la fiabilité de vos captures. Le segment brisé est la visualisation de vos captures GPS . Le segment est la visualisation du rang (ou d'une parallèle au rang).
Astuce : le segment permet de matérialiser un écart entre la position du capteur GPS et du capteur Physiocap (50 cm par exemple). On identifie des inter-segments qui varient régulièrement selon le sens de capture (aller ou retour). 

## 3 couches de point renommés

Le fichier CSV des points ainsi que les shapefile sont renommés.
Les points utilisés pour inter et Intra est nommé POINT_SANS_0.
Les points avec toutes les valeurs est nommé POINTS_AVEC_0
Les points avec seulement les valeurs à Zéro est nommés POINT_0_SEUL.

## 6 nouveaux attributs présent dans les vecteur de points :
- Altitude est la valeur de l'altitude donnée par le GPS. 
- Pdop est un indicateur qualitatif de la qualité de la capture GPS. * 
- Distance est la distance d'une point avec le point précédent. *
- Dérive est le pourcentage de déviation entre le point et le point théorique prévu à partir du point précédent. *
- Azimuth est l'orientation entre le point et son précédent. Il est un indicateur de la précision du GPS (ou de rang courbe (;)).
- Nbsart le nombre total de sarments filtrés. Ne pas confondre avec Nbsarm qui est le nombre de sarments filtrés au m linéaire.

Au niveau des vecteurs de segment par contour, on retrouve l’azimuth et la longueur de chaque segment.

Plus globalement il apparaît pour chaque attribut dans les vecteurs de moyennes, l'écart type et la médiane (préfixes respectifs EC_ et M_). 
Les vecteurs arrivant avec Physiocap 3 sont les segments * et les points sans mesure. 
Les points sans mesure sont des indicateurs de la qualité de la mesure ou du nombres de pieds manquant mesurés. Après filtrer, la thématique "Filtrer pas de mesure" est la plus facile analyse de la qualité de capture. Les points rouge autour du contour permette de valider la qualité de vos contours. Les points rouges dans la parcelle montre une éventuelle zone avec plus de points sans mesure. La densité par ha des points sans mesures donne un autre format de l'indicateur visuel.
Astuce ou révélation : après les moyennes Inter, la thématique "Inter pieds manquants" pour les points sans mesure d'un contour est en cours de validation pour vérifier si elle identifie correctement les pieds manquants que le capteur n'a pas trouver. A suivre ... 
Pour l'utilisation de la 3D (nouveauté de QGIS3), les attributs suivant rentrent dans la composante Z des vecteurs de points. Les vecteurs de points deviennent des 2.5D :
- DIAM (Diamètre moyen) pour les POINTS_SANS_0
- ALTITUDE pour les POINTS_AVEC_0
- VITESSE pour les POINTS_0_SEUL 
L'extension voit apparaître des thématiques 3D pour visualiser en 3D ces attributs. Elles ne sont pas choisies par défaut. La visualisation 2D reste le défaut.
Astuce : Vous pouvez rester au format des données de l'extension Physiocap 1.8.x, c'est à dire que vos shapefile et cvs restent sans :
- les nouveaux attributs de qualification de vos captures (altitude, pdop, distance, derive, azimuth, nbsart)
- segments de captures contigus et cohérentes.
Vous pouvez ainsi vérifier la non régression de l'extension Physiocap 3, mais ce mode n'est resté actif que pour re-traiter des données anciennes. Nous vous conseillons de passer aux format V3 pour utiliser les nouveaux attributs, les nouveaux vecteurs et la 3D.
* ces trois attributs sont détaillés dans les TIPS des seuils pour la création de segment