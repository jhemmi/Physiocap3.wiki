Voici le wiki de Physiocap3 qui documente tout ce que vous voulez savoir sur Physiocap.

> En cours : Fin 2021, des évolutions de Physiocap 3 se préparent pour permettre des utilisations toujours plus simples tout en conservant les cas d'usages existants. Livraison prévu fin 21. Voici les points en cours de développement :
* Notion de profil Physiocap qui permet de limiter à des usages ciblées un groupe d'utilisateur. Le paramétrage commun (même seuils de filtre, liste de cépages ou communes spécifique, choix d'affichage commun, thématiques de coloriage communes) simplifie et homogénéise les usages d'un groupe. Pour compatibilité, le profil Standard correspond à votre utilisation habituelle. 
* Nouvel Onglet Calcul permet d'enchaîner dans un même onglet et une même séquence de calcul Filtre, Inter puis Intra   
* Création automatique d'un contour autour des points de capture Physiocap 
* Nouvel Onglet Agronomie permet de détailler les informations du vignoble, des sols et des modes de conduite
* Création de CSVT (CSV couplant les informations agronomiques, les résultats Physiocap et les géométries de contours) 
* Édition d'un PDF par parcelle 
 

**Si vous avez des besoins ou idées d'évolutions, le chantier est ouvert et pourrait se poursuivre début 2022. L'ouverture à de nouveaux formats de vecteur (csvt, geojson ou gpkg) serait bienvenue mais attend l'expression de vos besoins et vos contributions.**

> Pour mémoire : Fin 2021, QGIS 3.16 devient LTR. Cette version a provoqué quelques instabilités et n'a pas été testé avec Physiocap 3. Ne pas migrer vers 3.16 pour Physiocap 3 
En février 2020, QGIS 3.10 devient la dernière "LTR". La version 3.10.4 de l'extension φ est stable et entièrement testé sous QGIS 3. Vous pouvez choisir de l'adopter pour votre production. La stabilité de QGIS3 est suffisante pour l'extension Physiocap3. 
Attention, ni QGIS 2.14, ni QGIS 2.18 n'est supporté depuis mars 2020 : en conséquence, l'extension 1.8.4 ne sera plus supportée par jhemmi.eu.

La **documentation utilisateur de la version 3.4.0 LTR est [ici](https://drive.google.com/open?id=11vcbUVq-cTAJ5BHsjQ-FxqbbJOS4H7Bu).

La version 3 l'extension φ est une évolution majeure pour 4 raisons:
* QGIS3 est une évolution majeure.
* L'extension apporte de nouvelles fonctionnalités avec de [nouvelles couches et attributs](https://github.com/jhemmi/Physiocap3/wiki/Nouveaux-métriques-de-Physiocap-V3) qui permettent de qualifier la qualité de vos captures.
* Les possibilités d'interpolation sont d'une part simplifiées (vous pouvez décrire des attributs fixes d'interpolation pour enchaîner l'appel à plusieurs interpolations) et d'autres part ouvertes à ne nouveaux métriques qualifiant la qualité des captures.
* l'organisation des données produites par l'extension φ est clarifiée. Leur présentation dans les couches QGIS n'a pas changée. L'utilisation de Géopackage est ouvert pour le module Filtrer. 

> Vous pouvez tester l'extension Physiocap 3 avec le format des données de V2. Mais nous vous conseillons de cocher le choix "Attributs et vecteurs V3" (en haut de l'onglet Expert) pour profiter pleinement de la version 3 de l'extension φ. Vos archives calculées avec des version 2 pourront aussi être ouvertes avec la V3 en décochant "Attributs et vecteurs V3". 

