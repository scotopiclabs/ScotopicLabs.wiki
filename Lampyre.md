Lampyre est un script Python qui permet de traiter des données de points lumineux dans des formats variés et de produire en sortie les mêmes données dans un format normalisé (utilisable en particulier par Otus, le logiciel de simulation de la pollution lumineuse de DarkSkyLab).

> Cette documentation se rapporte à la version **1.7** de Lampyre (2022-05-11)

# Principe

Le processus de traitement Lampyre doit est paramétré afin de décrire le format du ou des fichier à traiter en entrée. Ce paramétrage se fait au travers d'un fichier au format Python 3 où l'on déclare un certain nombre de variables (entiers, réels, chaînes de caractères, liste, etc.). Une fois ce fichier de paramètres défini, le script python est lancé depuis une ligne de commande en spécifiant en argument le nom du fichier de paramètres. Un fichier texte, dont le nom est spécifié dans le fichier de paramètres, est alors créé à l'issue du traitement. En cas de problème, des messages d'erreur ou d'avertissement sont émis dans la console.

# Pré-requis

Le script Lampyre doit être exécuté dans un environnement Python 3.7 ou supérieur. Les librairies suivantes sont nécessaires à sa bonne exécution:
- _Numpy_ (manipulation de matrices)
- _Chardet_ (détection d'encodage de fichiers)
- _pandas_ (manipulation et analyse de données)
- _GeoPandas_ (manipulation de données géospatiales)
- _Fiona_ (lecture et écriture de données SIG)
- _Shapely_ (manipulation de données géométriques planaires)
- _pyproj_ (projections cartographiques et transformation de coordonnées)

Il est recommandé d'utiliser l'environnement *Anaconda 3* pour faciliter l'installation de la plupart de ces librairies.

# Syntaxe de lancement

Le traitement Lampyre doit être lancé depuis le dossier où se trouve le script `lampyre.py`. Le nom du fichier de paramètres, qui peut être quelconque au choix de l'utilisateur, doit posséder une extension `.py`. Le lancement de la commande se fait en spécifiant en unique argument du script le nom du fichier de paramètres en indiquant ou pas l'extension `.py`. La syntaxe de lancement est la suivante:

`python lampyre.py <nom du fichier de paramètres> [<format de sortie>]`

Par exemple, si l'on souhaite utiliser un fichier de paramètres `params_verdun.py`, le lancement du traitement se fait avec la commande suivante:

`python lampyre.py params_verdun`

L'argument `<format de sortie>` est optionnel. Il peut prendre deux valeurs:
- `otus`: la sortie de Lampyre est produite au format standard Otus. C'est la valeur par défaut si le format de sortie n'est pas spécifié sur la ligne de commande;
- `fdr`: la sortie de Lampyre est produite au format FDR (France Data Réseau).

Au lancement, Lampyre teste l'existence du fichier de paramètres spécifié et sort proprement s'il n'est pas trouvé.

# Syntaxe du fichier de paramètres

Les fichiers de paramètres doivent strictement se conformer à la syntaxe Python 3. Ils sont directement importés par le script Lampyre, et chaque paramètre peut donc être vu comme une variable globale Python. Les noms des paramètres sont systématiquement en minuscules. Même si la plupart des paramètres sont indiqués comme optionnels, il faut malgré tout qu'il soient déclarés (une chaîne de caractères vide doit être fournie sous la forme `''` ou `""` ou bien s'il s'agit d'une liste une liste vide doit être fournie sous la forme `[]`).

## Paramètres sur les entrées et sorties

Paramètre | Type | Statut | Description
----------|------|--------|------------
`params_id` | string | Obligatoire | **Identification du jeu de paramètre.**<br>Il s'agit d'une chaîne de caractère quelconque qui identifie le jeu de paramètres défini.<br><br>_Exemple:_<br>```params_id = "Marseille"```
`input_dir` | string | Optionnel | **Chemin d'accès au dossier qui contient les données à traiter.**<br>Ce paramètre peut être utilisé si l'on a plusieurs fichiers de données à traiter et que l'on ne souhaite pas répéter pour chaque fichier le chemin d'accès. Si on ne souhaite pas l'utiliser, ce paramètre doit être une chaîne de caractères vide de la forme `''` ou `""`.<br><br>_Exemple:_<br>```input_dir = 'D:/data/2020-07-07 Données de points lumineux/Shapefiles'```
`input_file` | list | Obligatoire | **Liste des fichiers à traiter durant le processus Lampyre.**<br>Il s'agit d'une liste de chaîne de caractères, chaque élément de cette liste représentant un fichier à traiter. Le nom de fichier peut inclure un wildcard (caractère *), auquel cas plusieurs fichiers peuvent être regroupés en une seule déclaration. La spécification du fichier peut inclure le chemin d'accès complet. Si ce dernier n'est pas fourni, soit le fichier de données est dans le même dossier que le script Lampyre (ce qui n'est pas conseillé), soit le paramètre `input_dir` doit être défini (qui spécifie le chemin d'accès de tous les fichiers à traiter).<br><br>_Exemple:_<br>```input_files = ['Bouc_Bel_Air_Pl.shp', 'Pelissanne_PL.shp', 'Saint_Martin_de_Crau_PL.shp']```
`output_file `| string | Optionnel | **Nom du fichier texte de sortie.**<br>Le nom du fichier de sortie peut être un simple nom de fichier, auquel cas il est créé dans le dossier où se trouve le script Lampyre. Il peut aussi inclure un chemin d'accès pour produire le fichier de sortie dans un autre dossier. Si ce paramètre est une chaîne vide, le nom du ou des fichiers d'entrée, spécifié à l'aide du paramètre `input_file`, est utilisé pour créer le ou les fichiers de sortie. Dans ce cas, la chaîne de caractère `lampyre_ `est ajoutée en tête du nom de fichier et l'extension `.txt` est utilisée. <br><br>_Exemple:_<br>```output_file = './marseille.txt'```
`town_file `| string | Optionnel | **Nom du fichier de sortie contenant la liste des communes.**<br>Si ce paramètre est non vide, la liste des communes trouvées durant le traitement est produite dans le fichier spécifié. Le format utilisé est le format numéro 4 utilisé par le logiciel de simulation de la pollution Otus.<br><br>_Exemple:_<br>```town_file = './liste_des_communes.txt'```

## Paramètres sur les communes

Paramètre | Type | Statut | Description
----------|------|--------|------------
`input_names` | list | Optionnel | **Noms et codes INSEE des communes correspondant aux fichiers d'entrée.**<br>Ce paramètre permet d'indiquer quels sont les noms des communes, ainsi que leurs codes INSEE, correspondant à chacun des fichiers d'entrée spécifiés dans le paramètre `input_files`. Il s'agit d'un paramètre optionnel puisque les fichiers d'entrée ne se rapportent pas nécessairement à une seule commune et qu'il existe d'autres méthodes pour identifier les communes auxquelles sont attachés les points lumineux. Chaque élément de la liste est constitué par une sous-liste avec deux éléments, le premier étant une chaîne de caractères avec le nom de la commune et le second étant une chaîne de caractères avec le code INSEE.<br><br>_Exemple:_<br>```input_names = [['Bouc-Bel-Air', '13015'], ['Pélissanne', '13069'], ['Saint-Martin-de-Crau', '13097']]```
`ignore_towns_name` | list | Optionnel | **Liste des communes (identifiées à l'aide de leur nom) à ignorer durant le traitement des données.**<br>Il peut être utile d'ignorer les points lumineux de certaines communes dans le processus de traitement, et ce paramètre permet de spécifier ces communes à l'aide de leur nom. Si ce paramètre n'est pas utilisé, une liste vide `[]` doit être spécifiée.<br><br>_Exemple:_<br>```ignore_towns_name = [ 'Collat', "Saint-Ferréol-d'Auroure" ]```
`ignore_towns_insee` | list | Optionnel | **Liste des communes (identifiées à l'aide de leur code INSEE) à ignorer durant le traitement des données.**<br>Il peut être utile d'ignorer les points lumineux de certaines communes dans le processus de traitement, et ce paramètre permet de spécifier ces communes à l'aide de leur code INSEE (qui est une chaîne de caractères et pas un entier). Si ce paramètre n'est pas utilisé, une liste vide `[]` doit être spécifiée.<br><br>_Exemple:_<br>```ignore_towns_insee = ['87202', '87143', '87118']```
`dic_loc_fixes` | dictionary | Optionnel | **Dictionnaire pour associer des points en latitude / longitude à des communes.**<br>Dans certains cas, il est nécessaire de localiser des points lumineux spécifiques et de les associer à une commune particulière (nom de la commune et code INSEE). Pour cela, il suffit de définir une entrée dans le dictionnaire en spécifiant les coordonnées géographiques en latitude / longitude et en associant à ce point le nom de la commune et son code INSEE. Les coordonnées géographiques fournies doivent être exactement celles du point à une très légère tolérance près, ceci pour éviter les confusions sur les points lumineux proches. La syntaxe d'une entrée dans le dictionnaire est la suivante: `(<latitude>, <longitude>): ('<nom de la commune>', '<code INSEE>')`.<br><br>_Exemple:_<br>```dic_loc_fixes = {(45.920475, 1.349966): ('Rilhac-Rancon', '87125'), (45.816305, 1.415420): ('Aureil', '87005')}```

## Paramètres sur le format d'entrée et le système de projection

Paramètre | Type | Statut | Description
----------|------|--------|------------
`input_format` | string | Obligatoire | **Définition du format d'entrée du ou des fichiers à traiter.**<br>Plusieurs formats d'entrée sont possibles:<br>- `XLS`: Format Excel<br>- `CSV` ou 'TXT': Format texte avec un séparateur spécifique<br>- `DBF`: Format de base de données DBase<br>- `SHP`: Format shapefile<br>- `GPKG`: Format GeoPackage.<br>Pour les formats textuels XLS, CSV et TXT, la déclaration des colonnes doit être disponible en tête du fichier (ou bien après quelques lignes qui seront ignorées à l'aide du paramètre `input_ignore_lines`).<br><br>_Exemple:_<br>```input_format = 'SHP'```
`input_ignore_lines`| integer | Obligatoire | **Nombre de lignes à ignorer en tête du fichier.**<br>Pour les fichiers d'entrée au format XLS et CSV, il peut être nécessaire de supprimer un certain nombre de lignes en tête du fichier (jusqu'à la ligne de déclaration des colonnes). Ce paramètre est ignoré pour formats d'entrée autres que les formats XLS et CSV. Par défaut, si aucune ligne ne doit être ignorée, ce paramètre doit prendre la valeur `0`.<br><br>_Exemple:_<br>```input_ignore_lines = 2```
`source_crs` | string | Optionnel | **Spécification du système de projection utilisé dans le ou les fichiers d'entrée.**<br>Lampyre attend par défaut que la géolocalisation des points lumineux soit fournie dans le CRS EPSG:4326 (WGS 84). Si ce n'est pas le cas, il convient de spécifier le CRS utilisé pour géolocaliser les points lumineux dans le ou les fichiers d'entrée à l'aide de ce paramètre `source_crs`. La spécification du CRS source se fait selon la syntaxe `epsg:<nnnn>` (la casse est importante) où `<nnnn>` est le numéro normalisé du CRS (par exemple 2154 pour la projection Lambert 93). Le changement de projection est disponible pour les formats SHP, GPKG, CSV et XLS.<br><br>_Exemple:_<br>```source_crs = 'epsg:2154'```
`separator` | string | Obligatoire pour le format CSV | **Séparateur utilisé dans les fichiers d'entrée au format CSV ou TXT.**<br>Lorsque le format CSV est utilisé pour les données d'entrée, il est nécessaire de spécifier le séparateur utilisé entre les différents champs. Pour les autres formats, ce paramètre est ignoré.<br><br>_Exemple:_<br>```separator = ';'```

## Paramètres de définition des colonnes

Paramètre | Type | Statut | Description
----------|------|--------|------------
`dic_col_rename` | dictionary | Optionnel | **Renommage de noms de colonnes.**<br> Ce dictionnaire permet de renommer des colonnes en utilisant des expressions régulières `regex` (voir [Regex](https://cheatography.com/davechild/cheat-sheets/regular-expressions/)). Cette fonctionnalité permet d'utiliser un même template pour plusieurs fichiers de données de structure similaire mais avec des noms de colonne différents.<br><br>_Exemple:_<br>```dic_col_rename = { 'code[_,-]armoi': 'Armoire' }```
`col_filter` | string | Optionnel | **Spécification du nom de la colonne pour filtrer les données d'entrée.**<br> Ce paramètre doit être utilisé conjointement avec la liste `filter_remove` (voir ci-dessous) qui permet d'indiquer les valeurs provoquant l'élimination des enregistrements.<br><br>_Exemple:_<br>```col_filter = 'Type Table'```
`filter_remove` | list | Optionnel | **Liste de valeurs pour filtrer les données d'entrée.**<br>Si l'on souhaite filtrer les données selon une colonne spécifique, il est possible de spécifier une liste de valeurs pour la colonne concernée à l'aide de ce paramètre. La colonne sur laquelle le filtre doit s'appliquer est définie à l'aide du paramètre `col_filter`.<br><br>_Exemple:_<br>```filter_remove = ['ARM']```
`col_insee` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient le code INSEE de la commune.**<br>Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. D'autres méthodes existent pour déterminer le code INSEE si cette information n'est pas disponible dans les fichiers de données.<br><br>_Exemple:_<br>```col_insee = 'insee_commune'```
`force_insee` | string | Optionnel | **Code INSEE à forcer pour tous les enregistrements des fichiers d'entrée.**<br>Il est possible de forcer un seul code INSEE pour tous les points lumineux à l'aide de ce paramètre.<br><br>_Exemple:_<br>```force_insee = '63430'```
`dic_insee` | dictionary | Optionnel | **Dictionnaire pour modifier des codes INSEE.**<br>Ce dictionnaire peut être utilisé pour transformer des codes INSEE incorrects.<br><br>_Exemple:_<br>```dic_insee = {'24702': '24253'}```
`col_name` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient le nom de l'agglomération.**<br>Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. D'autres méthodes existent pour déterminer le nom de la commune si cette information n'est pas disponible dans les fichiers de données.<br><br>_Exemple:_<br>```col_name = 'nom_commune'```
`force_name` | string | Optionnel | **Nom de commune à forcer pour tous les enregistrements des fichiers d'entrée.**<br>Il est possible de forcer un seul nom de commune pour tous les points lumineux à l'aide de ce paramètre.<br><br>_Exemple:_<br>```force_name = 'Vauban'```
`capitalize_name` | integer | Optionnel | **Utilisation de majuscule pour les débuts de noms de communes.**<br>Ce paramètre permet d'indiquer que l'on souhaite formater les noms de communes avec une majuscule au début de chaque mot qui les compose (auquel ca ce paramètre doit être mis à `1`). La valeur par défaut est `0`.<br><br>_Exemple:_<br>```capitalize_name = 1```
`translate_name` | integer | Optionnel | **Indication que le nom de la commune doit être changé.**<br>Si ce paramètre est mis à `1` (valeur par défaut 0), le nom de la commune sera changé pour les points lumineux correspondants s'il se trouve dans le dictionnaire `dic_names` (voir ci-dessous).<br><br>_Exemple:_<br>```translate_name = 1```
`dic_names` | dictionary | Optionnel | **Dictionnaire pour renommer les communes.**<br>Ce dictionnaire permet de spécifier les règles de renommage des communes.<br><br>_Exemple:_<br>```dic_names = { "Val-d'Oronaye": "Val d'Oronaye", "La Roque-en-Provence": "Roquestéron-Grasse" }```
`col_reference` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient la référence du point lumineux.**<br>La référence doit être unique pour chaque point lumineux. Il est possible de spécifier une simple chaîne de caractères pour ce champ ou bien de spécifier une liste de chaînes de caractères. Dans ce dernier cas, le premier champ dans la liste dont le nom est trouvé dans un fichier de données est utilisé.<br>On peut aussi spécifier une référence _composite_, c'est à dire qu'elle sera constituée de 2 champs du fichier de données. Dans ce cas, la déclaration doit avoir la forme `@<field1>%<field2>` où `<field1>` est le nom du premier champ et `<field2>` le nom du second champ. Lors de la lecture des fichiers de données, la référence de chaque point lumineux sera ensuite assemblée à partir des valeurs de ces deux champs qui seront concaténées avec un caractère `_`.<br><br>_Exemple:_<br>```col_reference = 'label_plum'```
`list_ignore_ref` | list | Optionnel | **Filtre de données basé sur les références des points lumineux.**<br>Le paramètre `list_ignore_ref` permet de spécifier les points lumineux à éliminer des données en fonction des valeurs que peut prendre le champ qui fournit la référence du point lumineux. On peut par exemple éliminer tous les points lumineux qui ont le type de dispositif `12f32`. Les références doivent être fournies san,s majuscules et sans accents.<br><br>_Exemple:_<br>```list_ignore_ref   = ['52423332-bfb7-4307-85e5-4b630e14bcd4']```
`col_latitude` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient la latitude.**<br>Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. Un des couples (`col_latitude`, `col_longitude`) ou (`col_x`, `col_y`), ou bien le paramètre `col_point`, doit nécessairement être défini pour les fichiers de données au format CSV, TXT ou XLS. Ce n'est pas le cas pour les fichiers SHP ou GPKG qui peuvent intégrer le géoréférencement des points de manière non explicite dans la table attributaire du fichier. L'utilisation des champs `col_latitude` et `col_longitude` est incompatible avec l'utilisation des champs `col_x` et `col_y`. 
`col_longitude` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient la longitude.**<br>Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. Ce paramètre doit être spécifié conjointement avec le paramètre `col_latitude`.
`col_x` | string | Optionnel | **Spécification du nom de la colonne qui contient la coordonnée X.**<br>Les coordonnées (X, Y) des points lumineux peuvent être extrait à l'aide de ces paramètres uniquement pour les fichiers de données au format CSV, TXT ou XLS. Si ces paramètres sont utilisés, le paramètre `source_crs` doit être renseigné de manière à pouvoir transformer les coordonnées (X, Y) en coordonnées géographiques WGS 84. L'utilisation des champs `col_x` et `col_y` est incompatibles avec l'utilisation des champs `col_latitude` et `col_longitude`.
`col_y` | string | Optionnel | **Spécification du nom de la colonne qui contient la coordonnée Y.**<br>Ce paramètre doit être spécifié conjointement avec le paramètre `col_x`.
`col_point` | string | Optionnel | **Spécification du nom de la colonne qui contient les coordonnées sous la forme POINT(x y e1 e2).**<br>Il doit y avoir au minimum 2 arguments dans la déclaration des points qui correspondent aux coordonnées x et y (qui doivent être les 2 premiers arguments des points). L'utilisation de cette commande est incompatible avec l'utilisation des champs `col_latitude`, `col_longitude`, `col_x` et `col_y`. Il requiert impérativement que le champ `source_crs` soit renseigné lui aussi. Le séparateur décimal des points peut être un `.` ou une `,`.
`col_geometry` | string | Optionnel | **Spécification du nom de la colonne qui contient les coordonnées sous la forme d'un champ textuel unique dans les fichiers d'entrée au format CSV.**<br>Le champ textuel doit inclure la latitude et la longitude séparées par une virgule (dans un sense ou dans l'autre). Ce champ doit obligatoirement être complété par la définition du champ `geometry_type` qui définit la syntaxe du champ de géométrie. L'utilisation de ce champ est incompatible avec l'utilisation des champs `col_latitude`, `col_longitude`, `col_x` et `col_y`. Le séparateur décimal des points doit être un `.`.
`geometry_type` | string | Optionnel | **Spécification du format utilisé pour la déclaration des coordonnées à l'aide du paramètre `col_geometry`.**<br>Les valeurs de ce paramètre à ce jour sont `lat_lon` où sont définies successivment la latitude et la longitude séparés par une virgule et `lon_lat` pour l'ordre inverse.
`col_height` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient la hauteur du dispositif.**<br>Les hauteurs doivent être exprimées en mètres dans les fichiers d'entrée. Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. Lampyre accepte des valeurs pour ce champ avec des formats variés: séparateurs décimal `,` ou `.`, 'caractères `m` et `c`, présence d'espaces, valeur `sol`.
`dic_height` | dictionary | Optionnel | **Dictionnaire pour remplacer des strings indésirables dans le champ `col_height`.**<br>Ce dictionnaire peut être utilisé pour éliminer les valeurs non valides présentes dans les données en ce qui concerne la hauteur des dispositifs. Il suffit d'associer une chaîne de caractère à une autre (par exemple une chaîne vide) dans le dictionnaire.<br><br>_Exemple:_<br>```dic_height = {'.ENCASTRE': '', 'INCONNU': ''}```
`col_lamp` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient le type de la lampe.**<br>Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. Il est conseillé de toujours se ramener à un des 11 types fondamentaux de lampes à l'aide des dictionnaires sur les types de lampe (voir plus bas). Les 11 types fondamentaux sont les suivants: `Inconnu`, `SBP` (sodium basse pression), `SHP` (sodium haute pression), `INC` (incandescence), `HAL` (halogène), `VM` (vapeurs de mercure), `IM` (iodures métalliques ou halogénures métalliques), `TF` (tube fluorescent), `FC` (fluocompacte), `IND` (induction), et `LED` (LED). Si la valeur du champ contient le caractère `/`, on utilise la première valeur trouvée dans la déclaration multiple. Si la champ `parse_lamp` est positionné à `1`, les valeurs du champ `col_lamp` seront interprétés pour extraire à la fois le type de la lampe et la puissance (voir ci-dessous).<br><br>_Exemple:_<br>```col_lamp = ['TYPE_SOURC', 'Libell? _1', 'TYPE_LAMPE', 'Source/Typ']```
`col_nb_lamps` | integer | Optionnel | **Désignation du champ qui contient le nombre de lampes associé à chaque dispositif.**<br>Certaines bases de données points lumineux spécifient la puissance d'une lampe ainsi que le nombre de lampe qu'intègrent les points lumineux. La puissance totale du point lumineux est alors calculée en multipliant la puissance unitaire par le nombre de lampes.
`parse_lamp` | integer | Obligatoire | **Indication que la définition de la lampe intègre aussi l'information de puissance.**<br>Dans certains fichiers de données, un même champ intègre à la fois l'information sur le type de lampe et la puissance de la lampe. Si l'on positionne ce paramètre `parse_lamp` à `1`, Lampyre va chercher à extraire du champ `col_lamp` ces deux informations en faisant l'hypothèse qu'elles sont séparées par un caractère espace. Par défaut, le paramètre `parse_lamp` doit être positionné à `0`.
`strip_lamp` | integer | Obligatoire | **Indication que l'on souhaite supprimer les chiffres, les `_` et des espaces multiples dans le nom des lampes.**<br>Certains noms de lampes sont pollués par des caractères indésirables qui complexifient le parsing. Cette commande permet de supprimer les plus courants.
`parse_lamp_ignore` | list | Optionnel | **Suppression de certaines parties d'un champ de type de lampe.**<br>Le paramètre `parse_lamp_ignore` permet de spécifier les chaînes de caractères à éliminer dans les types de lampes.<br><br>_Exemple:_<br>```parse_lamp_ignore  = ['+', 'réduction', 'nocturne', 'Sélénium', 'reduction']```
`list_ignore_lamp` | list | Optionnel | **Filtre de données basé sur le type de lampe.**<br>Le paramètre `list_ignore_lamp` permet de spécifier les points lumineux à éliminer des données en fonction des valeurs que peut prendre le champ qui fournit le type de lampe. On peut par exemple éliminer tous les points lumineux qui ont le type de lampe `mobilier urbain`.<br><br>_Exemple:_<br>```list_ignore_lamp = ['abribus', 'colonne publicitaire', 'cabine telephonique', 'mupi', 'mupi senior', 'ris']```
`ignore_empty_lamp` | integer | Obligatoire | **Indication que les enregistrements qui n'ont pas de type de lampe défini sont ignorés.**<br>Si ce paramètre est mis à 1, cela indique que lors de la lecture des données les points lumineux avec un type de lampe non défini sont ignorés.
`dic_parse_lamp` | dictionary | Optionnel | **Dictionnaire pour modifier certains champs composites lampe / puissance.**<br>Ce dictionnaire peut être utilisé pour reformatter des champs composites lampe / puissance et éviter des erreurs.<br><br>_Exemple:_<br>```dic_parse_lamp = {'LED33,6W 6000': 'LED 33.6', 'LED39W': 'LED 39', 'LED14,8w': 'LED 4.8'}```
`col_power` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient la puissance en Watts.**<br>Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. Lampyre accepte des valeurs pour ce champ avec des formats variés: caractère `w` (pour Watt, en minuscule ou majuscule), présence d'espaces, présence de caractères `+` et `x` qui spécifient une addition ou une multiplication de valeurs de puissances en cas de lampes multiples, présence du caractère `/` qui indique que plusieurs valeurs de puissance sont présence et qu'il faut donc les additionner.
`col_power_alt` | string | Optionnel | **Spécification du nom d'une colonne alternative qui contient la puissance en Watts.**<br>Ce paramètre permet de spécifier une seconde colonne de puissance au cas où la première contient une valeur nulle. On attend pour cette colonne une valeur réelle avec le `.` comme séparateur décimal.
`parse_power` | integer | Optionnel | **Indication que le champ `power` est un champ complexe dont il faut extraire l'information de puissance.**<br>Si cette commande est positionnée à 1, on recherche dans l'ordre la première occurence de la chaîne "<int>w", "<int> w" et simplement "<int>" où "<int>" est un entier. Le caractère "w" peut être en majuscule ou minuscule.
`ignore_empty_power` | integer | Obligatoire | **Indication que les enregistrements qui n'ont pas de puissance définie sont ignorés.**<br>Si ce paramètre est mis à 1, cela indique que lors de la lecture des données les points lumineux avec une puissance non définie sont ignorés.
`power_zero_undef` | integer | Obligatoire | **Indication que les puissances nulles sont non définies.**<br>Si ce paramètre est mis à 1, cela indique que lors de la lecture des données, une puissance à 0 signifie que la puissance n'est pas définie. Si ce paramètre vaut 0, une puissance à 0 signifie que le point lumineux n'est pas alimenté.
`col_flux` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient le flux lumineux en lumens.**<br>Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. Le flux doit être exprimé en lumens et la valeur du champ peut contenir le string `lm` ou `LM`.
`col_ulr` | string | Optionnel | **Spécification du nom de la colonne qui contient le ULR.**<br>La valeur du champ doit être un entier ou un réel et l'ULR doit être exprimé entre 0 et 100. Les ULR sous la forme '0%' et '< 1%' sont aussi interprétés correctement.
`ulr_factor` | float | Obligatoire | **Facteur multiplicatif à appliquer aux ULR.**<br>Si ce paramètre est différent de 1, il sera utilisé comme facteur multiplicatif appliqué aux valeurs d'ULR obtenues à partir de la colonne `col_ulr` de manière à obtenir un ULR entre 0 et 100. Par défaut, la valeur 1 doit être utilisée.
`default_ulr` | integer | Obligatoire | **Indication qu'il faut utiliser des valeurs par défaut des ULR par type de lampe.**<br>Si ce paramètre est mis à `1`, Lampyre va utiliser des valeurs d'ULR spécifiques pour les différents types de lampe rencontrés durant le traitement. Ces valeurs dont définies à l'aide du paramètre `ulr_values` (voir ci-dessous). Par défaut, ce paramètre doit prendre la valeur `0`.
`ulr_values` | list | Optionnel | **Spécification des valeurs d'ULR pour les 11 types de lampe.**<br>Il est possible d'affecter des valeurs d'ULR spécifiques pour les 11 types de lampe standards connus par Lampyre (Inconnu, SBP, SHP, INC, HAL, VM, IM, TF, FC, IND, LED). Ces valeurs sont fournies sous forme d'une liste de 11 entiers. Pour que ces valeurs soient utilisées par Lampyre, il faut que le paramètre `default_ulr` soit positionné à `1`.<br><br>_Exemple:_<br>```ulr_values = [14, 14, 14, 20, 50, 30, 30, 35, 30, 14, 5]```
`dic_ulr` | dictionary | Optionnel | **Dictionnaire pour modifier les champs de ULR.**<br> Ce dictionnaire permet transformer des valeurs d'ULR non numériques en valeurs numériques.<br><br>_Exemple:_<br>```dic_ulr = {'BON - inf 1%': '0', 'MOYEN - entre 1 et 8%': '5', 'MAUVAIS - sup. 8%': '14'}```
`col_ctemp` | string /&nbsp;list | Optionnel | **Spécification du nom de la colonne qui contient la température de couleur.**<br>Il est possible de spécifier plusieurs noms de colonne à l'aide d'une liste dans le cas où l'on traite dans un même fichier de paramètres plusieurs fichiers d'entrée avec des noms de colonne différents. La température de couleur soit être exprimée en Kelvins et la valeur du champ doit être un entier ou un réel. La valeur numérique peut être suivie du symbole `K` ou du symbole `°`.
`parse_ctemp` | integer | Obligatoire | **Indication que la définition de la température de couleur est intégré au sein d'un champ complexe**<br>Dans certains fichiers de données, un même champ peut intègrer plusieurs informations. Si l'on positionne ce paramètre `parse_ctemp` à `1`, Lampyre va chercher à extraire du champ `col_ctemp` la température de couleur sous la forme '<nnn>K' ou bien '<nnn> K' (avec le symbole Kelvin en minuscules ou majuscules). Par défaut, le paramètre `parse_ctemp` doit être positionné à `0`.
`col_streetlight` | string | Optionnel | **Spécification du nom de la colonne qui contient le type du luminaire.**<br>La valeur du champ peut être une chaîne de caractères quelconque.
`col_nbls` | string | Optionnel | **Spécification du nom de la colonne qui contient la déclaration des foyers multiples.**<br>La valeur du champ peut être une chaîne de caractères quelconque. Lors du parsing, plusieurs points lumineux identiques et à la même localisation pourront être produits en fonction de la valeur associée à ce champ. Une valeur nulle indique qu'aucun point lumineux ne sera produit.
`list_ignore_sl` | list | Optionnel | **Filtre de données basé sur le type de dispositif.**<br>Le paramètre `list_ignore_sl` permet de spécifier les points lumineux à éliminer des données en fonction des valeurs que peut prendre le champ qui fournit le type de dispositif. On peut par exemple éliminer tous les points lumineux qui ont le type de dispositif `luminaire souterrain`.<br><br>_Exemple:_<br>```list_ignore_sl = ['luminaire souterrain']```
`col_comment` | string | Optionnel | **Spécification du nom de la colonne qui contient un commentaire.**<br>La valeur du champ peut être une chaîne de caractères quelconque.
`col_tag` | string | Optionnel | **Spécification du nom de la colonne qui contient un tag.**<br>La valeur du champ peut être une chaîne de caractères quelconque. Si l'on spécifie la valeur `@insee_reference` ou `@name_reference` pour ce champ, les valeurs des champs `col_insee` (ou `col_name`) seront assemblées avec les valeurs des champs `col_reference` pour former la valeur du tag.<br>On peut aussi spécifier un tag _composite_, c'est à dire qu'il sera constitué d'une chaîne de caractère fixe suivi d'un champ du fichier de données. Dans ce cas, la déclaration doit avoir la forme `@%<string>%<field>` où `<string>` est la chaîne de caractères fixe et `<field>` le nom du champ de données. Lors de la lecture des fichiers de données, le tag de chaque point lumineux sera ensuite assemblé à partir de cette chaîne de caractères fixe et de la valeur du champ qui seront concaténées sans ajout d'espace.<br><br>_Exemple:_<br>```col_tag = '@name_reference'```

_Exemple:_<br>
```
dic_col_rename     = {                      # Dictionnaire pour renommer les colonnes
                        '.* Ba_3': 'lampyre_type_lampe',
                        '.* Ba_4': 'lampyre_puissance',
                        '.* Ba_5': 'lampyre_ctemp'
                     }
col_filter         = ''                     # Colonne pour filtrer les données
col_insee          = ''                     # Colonne qui contient le code INSEE de la commune
col_name           = ''                     # Colonne qui contient le nom de l'agglomération
col_reference      = 'ID'                   # Colonne qui contient la référence du point lumineux
col_latitude       = ''                     # Colonne qui contient la latitude
col_longitude      = ''                     # Colonne qui contient la longitude
col_x              = ''                     # Colonne qui contient la coordonnée X
col_y              = ''                     # Colonne qui contient la coordonnée Y
col_point          = ''                     # Colonne qui contient les coordonnées sous la forme POINT(x y e1 e2)
col_height         = 'HAUTEUR'              # Colonne qui contient la hauteur du dispositif
col_lamp           = 'lampyre_type_lampe'   # Colonne qui contient le type de la lampe
col_power          = 'lampyre_puissance'    # Colonne qui contient la puissance
col_power_alt      = ''                     # Colonne qui contient la puissance (seconde option en cas le premier item est à 0)
col_flux           = ''                     # Colonne qui contient le flux lumineux en lumens
col_ulr            = ''                     # Colonne qui contient le ULR
col_ctemp          = 'lampyre_ctemp'        # Colonne qui contient la température de couleur
parse_ctemp        = 1                      # Parsing de la température de couleur
col_streetlight    = ''                     # Colonne qui contient le type du luminaire
col_comment        = ''                     # Colonne qui contient un commentaire
col_tag            = '@name_reference'      # Colonne qui contient un tag (ou bien une déclaration d'assemblage)
```

## Paramètres de colonnes spécifiques au format FDR

Les paramètres suivantes sont spécifiquement utilisés pour le format FDR de sortie.

Paramètre | Type | Statut | Description
----------|------|--------|------------
`col_nightprofile` | string | Optionnel | **Déclaration d'un profile nocturne pour la sortie FDR.**<br> Ce paramètre permet de déclarer un champ où sont fournies des informations concernant le profil nocturne (allumage et extinction) du point lumineux. Il est possible de renommer les profils nocturnes à l'aide du dictionnaire `dic_nightprofile`.`
`dic_nightprofile` | dictionary | Optionnel | **Déclaration d'un dictionnaire pour les profils nocturnes.**<br> Ce dictionnaire permet de renommer des profils noturnes déclarés à l'aide du paramètre `col_nightprofile`.`
`col_dimming` | string | Optionnel | **Déclaration d'une plage de variation pour la sortie FDR.**<br> Ce paramètre permet de déclarer un champ où sont fournies des informations concernant d'éventuelles plages de variation du point lumineux. Il est possible de renommer les plages de variation à l'aide du dictionnaire `dic_dimming`.`
`dic_dimming` | dictionary | Optionnel | **Déclaration d'un dictionnaire pour les plages de variation.**<br> Ce dictionnaire permet de renommer des plages de variation déclarées à l'aide du paramètre `col_dimming`.`
`col_adaptative` | string | Optionnel | **Déclaration d'un éclairage adaptatif pour la sortie FDR.**<br> Ce paramètre permet de déclarer un champ où sont fournies des informations concernant un éventuel éclairage adaptatif du point lumineux. Il est possible de renommer les éclairages adaptatifs à l'aide du dictionnaire `dic_adaptative`.`
`dic_adaptative` | dictionary | Optionnel | **Déclaration d'un dictionnaire pour les éclairages adaptatifs.**<br> Ce dictionnaire permet de renommer des éclairages adaptatifs déclarées à l'aide du paramètre `col_adaptative`.`

## Shapefiles pour la détermination des communes

Plutôt que d'obtenir les codes INSEE et les noms de communes auxquels appartiennent les point lumineux dans les données d'entrée elles-mêmes, il est possible d'obtenir ces informations dans des shapefiles qui contiennent les contours des communes. Chaque point lumineux sera alors positionné par rapport à ces contours et le code INSEE ainsi que le nom de la commune seront alors utilisés.

Paramètre | Type | Statut | Description
----------|------|--------|------------
`shp_town_limits` | string | Optionnel | **Spécification du shapefile qui contient les contours des communes.**<br>Si ce paramètre n'est pas une chaîne vide, on considère qu'il convient d'obtenir systématiquement les noms de communes depuis le shapefile spécifié. Les paramètres `shp_town_name` et `shp_town_insee` doivent aussi être définis (voir ci-dessous).
`shp_town_name` | string | Optionnel | **Nom de l'attribut qui contient l'information de nom des communes.**<br>Ce paramètre permet d'indiquer quel est l'attribut qui contient le nom des communes dans le shapefile spécifié au travers du paramètre `shp_town_limits`.
`shp_town_insee` | string | Optionnel | **Nom de l'attribut qui contient l'information de code INSEE.**<br>Ce paramètre permet d'indiquer quel est l'attribut qui contient les codes INSEE dans le shapefile spécifié au travers du paramètre `shp_town_limits`.

_Exemple:_<br>
```
shp_town_limits   = 'D:/data/Communes/Communes 2019 Rhône.shp'
shp_town_name     = 'nom'                   # Colonne qui contient les noms des communes
shp_town_insee    = 'insee'                 # Colonne qui contient les codes INSEE des communes
```

## Dictionnaire des types de lampe

Il est recommandé de ramener tous les types de lampe à 11 types fondamentaux: `Inconnu`, `SBP` (sodium basse pression), `SHP` (sodium haute pression), `INC` (incandescence), `HAL` (halogène), `VM` (vapeurs de mercure), `IM` (iodures métalliques ou halogénures métalliques), `TF` (tube fluorescent), `FC` (fluocompacte), `IND` (induction), et `LED` (LED).

Pour cela, il convient de remplir un dictionnaire qui transformera les types de lampe trouvés dans les fichiers de données en entrée et les ramènera à un des 11 types fondamentaux.

Paramètre | Type | Statut | Description
----------|------|--------|------------
`dic_lamps_full` | dictionary | Optionnel | **Dictionnaire des types de lampe avec une recherche compète sur le nom.**<br>Ce dictionnaire permet de réaliser un renommage des types de lampe en faisant une recherche sur le nom complet.
`dic_lamps_part` | dictionary | Optionnel | **Dictionnaire des types de lampe avec une recherche partielle sur le nom.**<br>Ce dictionnaire permet de réaliser un renommage des types de lampe en faisant une recherche partielle sur le nom.

_Exemple:_<br>
```
dic_lamps_full = {
   'Fluocompact': 'FC',
   'Cosmopolis': 'IM',
   'Mixte': 'Inconnu',
   'Tube fluo': 'TF',
   'Incandescence': 'INC'
}
```

# Format de sortie Otus

Le format de sortie Otus de Lampyre est un format textuel avec la tabulation comme séparateur. Les colonnes suivantes sont produites dans les fichiers de sortie:
- `Town Code` Code INSEE de la commune à laquelle appartient le point lumineux (string)
- `Town Name` Nom de la commune à laquelle appartient le point lumineux (string)
- `Reference` Référence unique pour le point lumineux (string)
- `Latitude` Latitude du point lumineux en degrés avec le `.` comme séparateur décimal (float)
- `Longitude` Longitude (positive à l'Est) du point lumineux en degrés avec le `.` comme séparateur décimal (float)
- `Power` Puissance du point lumineux en watts (integer)
- `Flux` Flux du point lumineux en lumens (integer)
- `Streetlight Type` Type du dispositif du point lumineux (string)
- `Lamp Type` Type de lampe associé au point lumineux (string)
- `ULR` ULR du point lumineux entre **0 et 1** avec le `.` comme séparateur décimal (float)
- `Color Temperature` Température de couleur du point lumineux en Kelvins (integer)
- `Albedo` Albédo du point lumineux entre **0 et 1** avec le `.` comme séparateur décimal (float)
- `Height` Hauteur du point lumineux en mètres avec le `.` comme séparateur décimal (float)
- `Tag` Tag associé au point lumineux (string)
- `Comment` Commentaire associé au point lumineux (string)

# Type de lampe standards

Les codes des types de lampe standards qu'il est recommandé d'utiliser en sortie de Lampyre sont les suivants:

Type de lampe| Code
-------------|-----
Inconnu | `Inconnu`
Sodium basse pression | `SBP`
Sodium haute pression | `SHP`
Lampe à incandescence | `INC`
Halogène | `HAL`
Vapeurs de mercure (ballon fluo) | `VM`
Lampe aux halogénures métalliques (ou iodures métalliques) | `IM`
Tube fluorescent | `TF`
Lampe fluo-compacte | `FC`
Lampe à induction | `IND`
LED | `LED`

# Exemple complet

L'exemple suivante peut être utilisé comme base de départ pour un nouveau jeu de paramètres.

```
# -*- coding: utf8 -*-

# Définition des paramètres d'extraction
#********************************************************************************

#------------------------------------------ Entrées sorties
params_id          = "Démo"                 # Identification du jeu de paramètres
input_dir          = ''                     # Dossier contenant les données
                                            # Liste des fichiers à traiter
input_files        = [
                       './demo/points lumineux PNRCQ 2020.gpkg'
                     ]
output_file        = './demo/demo.txt'      # Nom du fichier de sortie si l'on ne veut pas utiliser les noms de fichier par défaut
town_file          = ''                     # Nom du fichier qui contiendra la liste des communes en format d'import Otus N° 4 (uniquement pour les shapefiles)

#------------------------------------------ Communes
input_names        = []                     # Noms des communes correspondant aux fichiers d'entrée
ignore_towns_name  = []                     # Liste de villes à ignorer dans l'importation
ignore_towns_insee = []                     # Liste de villes à ignorer dans l'importation
                                            # Dictionnaire pour associer des points en latitude / longitude à des agglomérations (nom et INSEE)
dic_loc_fixes      = {
                     }
                                            # Shapefile qui contient les limites de communes dans lesquelles chercher
shp_town_limits   = './demo/Communes 2019.shp'
shp_town_name     = 'nom'                   # Colonne qui contient les noms des communes
shp_town_insee    = 'insee'                 # Colonne qui contient les codes INSEE des communes

#------------------------------------------ Format d'entrée et le système de projection
input_format       = 'GPKG'                 # Format
input_ignore_lines = 0                      # Nombre de lignes à ignorer en tête du fichier
source_crs         = 'epsg:2154'            # EPSG source utilisé pour forcer un CRS
separator          = ''                     # Séparateur (utilisé uniquement pour les fichiers CSV)

#------------------------------------------ Définition des colonnes
dic_col_rename     = {                      # Dictionnaire pour changer les noms des colonnes
                     }
col_filter         = ''                     # Colonne pour filtrer les données
filter_remove      = []                     # Valeurs du filtre
col_insee          = ''                     # Colonne qui contient le code INSEE de la commune
force_insee        = ''                     # Code INSEE à forcer
                                            # Codes INSEE à changer
dic_insee          = {
                     }
col_name           = ''                     # Colonne qui contient le nom de l'agglomération
force_name         = ''                     # Nom d'agglomération à forcer
capitalize_name    = 0                      # Mettre des majuscules aux noms de communes avec le reste en minuscule
translate_name     = 0                      # Changer le nom s'il est dans un dictionnaire
dic_names          = {                      # Dictionnaire pour changer les noms de communes
                     }
col_reference      = ''                     # Colonne qui contient la référence du point lumineux
                                            # Enregistrements qu'il faut ignorer selon l'identifiant (sans majuscule et sans accent)
list_ignore_ref    = [
                     ]
col_latitude       = ''                     # Colonne qui contient la latitude
col_longitude      = ''                     # Colonne qui contient la longitude
col_x              = ''                     # Colonne qui contient la coordonnée X
col_y              = ''                     # Colonne qui contient la coordonnée Y
col_point          = ''                     # Colonne qui contient les coordonnées sous la forme POINT(x y e1 e2)
col_height         = 'hauteur'              # Colonne qui contient la hauteur du dispositif
                                            # Dictionnaire pour remplacer des strings indésirables dans le champ col_height
dic_height         = {
                     }
col_lamp           = 'type_ampoule'         # Colonne qui contient le type de la lampe
strip_lamp         = 0                      # Suppression des chiffres, de _ et des espaces multiples dans le nom des lampes
parse_lamp         = 0                      # Parsing éventuel du type de lampe
parse_lamp_ignore  = []                     # Supression des parties d'un champ de type de lampe
list_ignore_lamp   = []                     # Enregistrements qu'il faut ignorer selon le type de lampe (sans majuscule et sans accent)
ignore_empty_lamp  = 0                      # Ignore les enregistrement qui n'ont pas de type de lampe défini
                                            # Dictionnaire pour modifier certains champs composites lampe / puissance
dic_parse_lamp     = {
                     }
col_power          = 'puissance'            # Colonne qui contient la puissance
col_power_alt      = ''                     # Colonne qui contient la puissance (seconde option en cas le premier item est à 0)
ignore_empty_power = 0                      # Ignore les enregistrement qui n'ont pas de puissance définie
power_zero_undef   = 0                      # Power set at zero are considered undefined
col_flux           = ''                     # Colonne qui contient le flux lumineux en lumens
col_ulr            = 'ulor'                 # Colonne qui contient le ULR
ulr_factor         = 1                      # Facteur multiplicatif à appliquer à la valeur d'ULR (on attend un ULR entre 0 et 100)
default_ulr        = 0                      # Utilisation des valeurs par défaut des ULR par type de lampe
ulr_values         = []                     # Valeur d'ULR par défaut pour les 11 types de lampe
                                            # Dictionnaire pour modifier les champs de ULR
dic_ulr            = {
                     }
col_ctemp          = 'Temperature de couleur' # Colonne qui contient la température de couleur
parse_ctemp        = 0                      # Parsing éventuel de la température de couleur
col_streetlight    = 'type_lampadaire'      # Colonne qui contient le type du luminaire
                                            # Enregistrements qu'il faut ignorer selon le type de luminaire (sans majuscule et sans accent)
list_ignore_sl     = [
                     ]
col_comment        = 'Données sources'      # Colonne qui contient un commentaire
col_tag            = '@%Vérif terrain: %Vérif terrain' # Colonne qui contient un tag (ou bien une déclaration d'assemblage)

#------------------------------------------ Dictionnaires des types de lampe
                                            # Dictionnaire pour détecter les types de lampes. On fait une recherche sur le nom complet
                                            # Lors de la comparaison, tout est converti en minuscule et sans accent.
dic_lamps_full    = {
                    'LED 2700 K': 'LED',
                    'Iodure': 'IM',
                    'LED <2700 K': 'LED',
                    'Sodium HP': 'SHP',
                    'LED': 'LED',
                    'Vapeur de mercure': 'VM',
                    'LED 3000 K': 'LED',
                    'Inconnu': 'Inconnu',
                    'Fluo compacte': 'FC',
                    'LED 4000 K': 'LED',
                    'Incandescence': 'INC',
                    'Sodium BP Halogène': 'SBP',
                    'Halogénures métalliques': 'IM',
                    'LED > 4000 K': 'LED',
                    'Tube fluorescent': 'TF',
                    'Autre': 'Inconnu'
                    }
                                            # Dictionnaire pour détecter les types de lampes. On fait une recherche sur la partie du nom spécifiée.
                                            # Lors de la comparaison, tout est converti en minuscule et sans accent.
dic_lamps_part    = {
                    }

```
