Physiocap V3 apporte de nouvelles couches et de nouveaux attributs pour aider à l'analyse des données et de leurs qualités.

## Deux nouvelles couches de segments

Physiocap 3 apporte la nouvelle notion de segments de points qui se suivent en restant cohérents. Ces segments permettent de visualiser et d'analyser la qualité de l'acquisition GPS. 

> ATTENTION les filtres pour nettoyer les points bruts restent inchangé et n'utilisent pas les seuils pour les segments. Ce sont toujours (comme en V2) les points filtrés qui servent au calcul pour les moyennes Inter et les interpolations Intra. 

Deux types de segments sont créés: 
* le "segment brisé" conserve la position GPS capturée de chaque point. Il permet de visualiser la précision du GPS. En particulier, on peut matérialiser un manque de précision par des chevauchements de segments brisés. Dans ce cas, faire très attention à l'interpolation et au conclusion que l'on apporte. 
* le "segment" tire un trait unique pour matérialiser le passage moyen. Cette visualisation n'est pas la réalité de votre capture GPS, mais elle représente le rang. Elle permet de comparer des azimuths (orientation des rangs), matérialiser la plage de temps, vérifier la continuité et la cohérence des points capturés, Si ces segments sont longs et bien parallèles, la capture GPS est de qualité, l'interpolation aura du sens.

## Description des seuils utilisés pour créer les segments de points contigus et cohérents 

Quatre seuils sont utilisés pour créer les segments.
- les points cohérents ont une vitesse supérieure à une "Vitesse minimale" et inférieur à une "vitesse maximale". Les arrêts, passages dans une tournière, pannes sont ainsi isolés et considérés comme non cohérents pour l'analyse.
- le segment reste contigu car il garde un nombre de points supérieur au "Nombre minimum de points". On évite de garder des segments très courts (un point correspond à une seconde) : le segment reste ainsi une séquence de capture visualisable.
- la position de chaque point est comparée à une position théorique (calculée à partir de la vitesse donnée par le GPS du point précédent). Le pourcentage de dérive est la distance en % entre le nouveau point réel et la position théorique attendue. Le dépassement de "la dérive maximale" indique le début d'une déviation de la capture GPS. Ces points ne sont pas conservés dans le segment cohérent.
- le point est considéré cohérent quand la valeur de précision d'altitude (pdop : un indicateur de qualité de la mesure GPS) est inférieur au maximum. On identifie ainsi le début des déviations de la capture GPS.

> Ces deux derniers découpages de segment permettent d'écarter les points dont la valeur GPS est douteuse. 

Les informations de "distance au point précédent" et "% de dérive" sont stockés dans les vecteurs de points (shapefile) dans deux nouveaux attributs (DISTANCE et DERIVE). On peut ainsi retrouver et repérer les captures incohérentes (dans les tables d'attributs ou par superposition des points et des segments : les points qui ne sont pas sur les segments sont incohérents ou non contigus)

## Trois couches de points

Le fichier CSV des points ainsi que les shapefile sont renommés.

* les points utilisés pour Inter et Intra est nommé POINTS_SANS_0. 
* les points avec toutes les valeurs est nommé POINTS_AVEC_0
* les points avec seulement les valeurs à Zéro est nommés POINTS_0_SEUL. 

> Cette dernière couche apparaît avec V3. Les points sans mesure sont des indicateurs de la qualité de la mesure ou du nombres de pieds manquant mesurés. Après filtrer, la thématique "Filtrer pas de mesure" est la plus facile pour analyser rapidement de la qualité de capture. Les points rouge autour du contour permette de valider la qualité de vos contours. Les points rouges dans la parcelle montre une éventuelle zone avec beaucoup de points sans mesure. La densité par ha des points sans mesures donne un autre format de cet indicateur visuel.

## Six nouveaux attributs présents dans les vecteurs de points :

**Globalement dans les vecteurs de V3, il apparaît pour chaque attribut la moyennes, l'écart type et la médiane (préfixes respectifs EC_ et M_).** 

Les six nouveaux attributs :

* Altitude est la valeur de l'altitude donnée par le GPS. 
* Pdop est un indicateur qualitatif de la qualité de la capture GPS. 
* Distance est la distance d'un point avec le point précédent.
* Dérive est le pourcentage de déviation entre le point et le point théorique prévu à partir du point précédent.
* Azimuth est l'orientation entre le point et son précédent. Il est un indicateur de la précision du GPS. Il est exprimé en ° horaire par rapport au Nord).
* Nbsart le nombre total de sarments filtrés. Ne pas confondre avec Nbsarm qui est le nombre de sarments filtrés au m linéaire.

## Nouveaux attributs présents dans les vecteurs de contours :

La surface du contour (qui est supposé agronomique) permet de créer deux indicateurs :
* nombre de points de mesure par hectare (Mesure_ha). Contient les points à zéro.
* % de points sans mesure (0_mesure)

Avec V3, il apparaît la notion de nombre de sarment total.

Au niveau des vecteurs de segment par contour, on retrouve l’azimuth et la longueur de chaque segment.

