Voici le wiki de Physiocap3 qui documente tout ce que vous voulez savoir sur Physiocap.

> Les dernières versions depuis 3.16.15 apportent plusieurs évolutions à Physiocap 3. Permettre des utilisations toujours plus simples tout en conservant les cas d'usages existants :
* Notion de profil Physiocap qui permet de limiter à des usages ciblées un groupe d'utilisateur. Le paramétrage commun (même seuils de filtre, liste de cépages ou communes spécifique, choix d'affichage commun, thématiques de coloriage communes) simplifie et homogénéise les usages d'un groupe. Pour compatibilité, le profil Standard correspond à votre utilisation habituelle. 
* Nouvel Onglet Calcul permet d'enchaîner dans un même onglet et une même séquence de calcul Filtre, Inter puis Intra   
* Pssibilité de création automatique d'un contour autour des points de capture Physiocap 
* Nouvel Onglet Agronomie permet de détailler les informations du vignoble, des sols et des modes de conduite
* Création de CSVT (CSV couplant les informations agronomiques, les résultats Physiocap et les géométries de contours) 
* Édition d'un PDF par parcelle
* Intégration de SAGA7 disponible jusqu'à QGIS 3.28.
 
> Fin 2021, QGIS 3.16 devient LTR. QGIS 3.16.15 a permis de tester entièrement la version 3.16.15 de Physiocap 3 
La stabilité cette version de QGIS3 est satisfaisante pour l'extension Physiocap3. 

> En Avril 2022, QGIS 3.22 devient LTR. QGIS 3.22.5 a apporté des changement dans l'API QGIS et une nouvelle modification pour SAGA, ce qui a nécessité quelques corrections de l'extension. jhemmi.eu a aussi apporté une gestion du format geojson (remplaçant de shapefile). L'extension 3.22.5 est testé sous windows et en cours de test sous Ubuntu. Elle sera propulsée en juin 22 dans QGIS (après un test externe).
La stabilité cette version de QGIS3 est suffisante pour l'extension Physiocap3. 

> En Décembre 2023, QGIS 3.28 est la dernière LTR et 3.34 s'approche de la prochaine LTR. L'extension est mise à jour sous le nom 3.34.1. De très petites évolutions concernent l'API QGIS. QGIS 3.28 sera la dernière version à supporter SAGA. 3.34 n'integre plus SAGA et l'utilisateur devra installer et connecter SAGA avec Processing. Ce sera la fin d'une saga. A partir de 3.34, et comme QGIS, l'extension Physiocap ne supportera plus SAGA. L'instabilité de SAGA avait toujours généré de l'instabilité pour l'extension : il est possible que 3.34 soit une sorte d'extension LTR...
  
Ni QGIS 2.14, ni QGIS 2.18 n'est supporté depuis mars 2020 : en conséquence, l'extension 1.8.4 n'est plus supportée par jhemmi.eu.

La **documentation utilisateur de la version 3.4.0 LTR est [ici](https://drive.google.com/open?id=11vcbUVq-cTAJ5BHsjQ-FxqbbJOS4H7Bu).
N'hésitez pas à contribuer pour que la documentation 3.34 voit le jour.

La version 3 l'extension φ est une évolution majeure pour 4 raisons:
* QGIS3 est une évolution majeure.
* L'extension apporte de nouvelles fonctionnalités avec de [nouvelles couches et attributs](https://github.com/jhemmi/Physiocap3/wiki/Nouveaux-métriques-de-Physiocap-V3) qui permettent de qualifier la qualité de vos captures.
* Les possibilités d'interpolation sont d'une part simplifiées (vous pouvez décrire des attributs fixes d'interpolation pour enchaîner l'appel à plusieurs interpolations) et d'autres part ouvertes à ne nouveaux métriques qualifiant la qualité des captures.
* l'organisation des données produites par l'extension φ est clarifiée. Leur présentation dans les couches QGIS n'a pas changée. L'utilisation de Geojson et Géopackage sont disponibles (gpkg uniquement pour le traitement Filtrer). 

> Vous pouvez tester l'extension Physiocap 3 avec le **format des données** de V2. Mais nous vous conseillons de cocher le choix "Attributs et vecteurs V3" (dans l'onglet Expert) pour profiter pleinement de la version 3 de l'extension φ. Vos archives calculées avec des versions 2 pourront aussi être ouvertes avec la V3 en décochant "Attributs et vecteurs V3". 
