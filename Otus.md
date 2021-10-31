Otus est un outil dédié à l’étude de la pollution lumineuse. Il peut être vu comme une boîte à outils puisqu'il possède plusieurs fonctions distinctes qui ne sont pas forcément corrélées mais qui ont toutes trait à la pollution lumineuse:
- Simulation de la pollution lumineuse à partir de différents types de données
- Statistiques sur des données de points lumineux
- Analyse de données de radiance satellite
- Analyse des extinctions en cœur de nuit sur un territoire

Otus est entièrement écrit en Python 3 et possède une interface graphique qui rend son utilisation facile. Cette documentation a pour objectif de décrire de manière systématique l'interface et les différentes fonctions d'Otus (manuel de référence). Elle décrit aussi dans une deuxième partie des cas d'utilisation typiques d'Otus (manuel d'utilisation).

# Référence du logiciel Otus

_A développer_

# Utilisation du logiciel Otus

## Méthodologie de simulation en cœur de nuit

La simulation en cœur de nuit correspond à une situation où l’éclairage public des communes qui pratiquent l’extinction est éteint. Ce type de simulation est généralement réalisé à partir de jeux de radiances satellite VIIRS-DNB. En effet, le satellite SUOMI-NPP (qui embarque l’instrument VIIRS-DNB) est en position anti-solaire et réalise ses prises de vue vers 1h du matin en heure solaire. On considère qu’à cette heure les éclairages publics des communes pratiquant l’extinction sont éteints.

Le tableau suivant décrit la méthodologie pas à pas en utilisant les deux logiciels Otus (simulation de la pollution lumineuses et utilitaires) et QGIS (logiciel SIG).

|**Etape**|**Otus**|**QGIS**|
| :-: | :-: | :-: |
|1||<p>Définition de la zone de simulation centrée sur le territoire d’étude. Il faut inclure une large zone autour du territoire d’étude de façon à bien prendre en compte les sources de radiance importantes dans un rayon d’au moins 50 kilomètres autour du centre de la zone d’étude (ce rayon peut être inférieur ou supérieur selon la zone d’étude considérée).</p><p>Copier ensuite les coordonnées de la zone affichée dans QGIS à l’aide de l’outil « Copy Canvas Extent » présent dans la barre d’outils « Lat Lon Tools Toolbar ».</p>|
|2|Coller les coordonnées dans Otus à l’aide de la commande « Boundaries / Paste boundaries from clipboard ». Les coordonnées correctes sont maintenant affichées dans la zone « Boundaries » de l’interface d’Otus.||
|3|<p>Positionner les options suivantes dans Otus pour pouvoir réaliser une simulation S (simulation à partir uniquement de radiance satellite) :</p><p>- Mode de simulation R</p><p>- Dans les options de simulation à partir des radiances, utiliser l’option « Satellite » dans la zone « Radiance simulation mode ». Ne pas cocher l’option « Use declared discrete light sources ». En effet, on n’utilisera ici que les radiances satellite.</p><p>- Positionner correctement le jeu de radiance à utiliser, par exemple le jeu de radiance VNL V2 de 2020. Pour les années VNL V2 2014 à 2020, cocher l’option « Use stray-light corrected data » (ne pas utiliser cette option pour les années 2012 et 2013.</p>||
|4|Dans la zone « Simulation » en bas de la fenêtre Otus, cliquer le bouton « … » pour définir le nom et la localisation du fichier qui recevra le résultat de simulation. Définir aussi le pas de simulation en kilomètre dans la zone « Step (km) ». Utiliser par exemple 0,4 km pour une simulation sur une zone de 150 x 150 km. Cocher l’option « AS » (*Auto-Save*) si l’on souhait sauvegarder directement le résultat de la simulation. Sinon il sera possible de sauvegarder le résultat de la simulation plus tard à l’aide du bouton « Sp » (*Save Plot*).||
|5|Lancer la simulation avec le bouton « Run ».||
|6||Géoréférencer le résultat de la simulation dans QGIS à l’aide de la commande « Raster / Georeferencer…». Utiliser pour cela le fichier avec l’extension « .points » produit par Otus. Appliquer une opacité de 40% sur la couche créée de manière à voir le fond de carte et à adoucir les contours des zones de points lumineux.|

