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



