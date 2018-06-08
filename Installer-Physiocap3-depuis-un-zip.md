Vous pouvez utiliser cette démarche d'installation, si vous avez une bonne raison de ne pas installer la version du dépôt standard QGIS3 (Physiocap3 3.0.6 LTR).

Chargez le fichier zip envoyé par jhemmi.eu ou téléchargez depuis GitHub.

2 solutions alors :

* Lancez QGIS3 et dans le menu Extension trouver l'option d'installation à partir d'un zip. Choisir le zip et l'installation est réalisé (si le zip necontient pas un répertoire Physiocap3, vous devrez extraire le zip, renommer ce répertoire en Physiocap3 et refaire un nouveau zip)

* Extraire le répertoire contenu dans ce zip dans C:\Users\Utilisateur\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins sous Windows ou $HOME/.local/share/QGIS/QGIS3/profiles/default/python/plugins sous Linux. Renommez le nouveau répertoire "Physiocap3-3.X.X" en "Physiocap3". Relancez QGIS3. 
_Si vous n'avez jamais installé aucune extension sous QGIS, ouvrir le menu Extension, puis "Installer/Gérer les extensions" (onglet "Toutes") retrouver l'extension Physiocap et la cocher pour la rendre active. Vérifiez que c'est la bien la version du Zip File qui est active._

Dans la barre d'outils, l’icône "Phy" permet de lancer Physiocap3. Dans le menu Extension, le menu Physiocap permet aussi d’accéder à Physiocap3.

