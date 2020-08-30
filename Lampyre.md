Lampyre est un script Python 3 qui permet de traiter des données de points lumineux dans des formats variés et de produire en sortie les mêmes données dans un format normalisé.

# Principe

Le processus de traitement Lampyre doit est paramétré afin de décrire le format du ou des fichier à traiter en entrée. Ce paramétrage se fait au travers d'un fichier au format Python 3 où l'on déclare un certain nombre de variables (entiers, réels, chaînes de caractères, liste, etc.). Une fois ce fichier de paramètres défini, le script python est lancé depuis une ligne de commande en spécifiant en argument le nom du fichier de paramètres. Un fichier texte, dont le nom est spécifié dans le fichier de paramètres, est alors créé à l'issue du traitement. En cas de problème, des messages d'erreur ou d'avertissement sont émis dans la console.

# Syntaxe de lancement

Le traitement Lampyre doit être lancé depuis le dossier où se trouve le script `lampyre.py`. Le nom du fichier de paramètres, qui peut être quelconque au choix de l'utilisateur, doit posséder une extension `.py`. Le lancement de la commande se fait en spécifiant en unique argument du script le nom du fichier de paramètres sans indiquer l'extension `.py`. La syntaxe de lancement est donc:

`python lampyre.py <nom du fichier de paramètres>`

Par exemple, si l'on souhaite utiliser un fichier de paramètres `params_verdun.py`, le lancement du traitement se fait avec la commande suivante:

`python lampyre.py params_verdun`

# Syntaxe du fichier de paramètres

Les fichiers de paramètres doivent strictement se conformer à la syntaxe Python 3. Ils sont directement importés par le script Lampyre, et chaque paramètre peut donc être vu comme une variable globale Python. Les noms des paramètres sont systématiquement en minuscules. Même si la plupart des paramètres sont indiqués comme optionnels, il faut malgré tout qu'il soient déclarés (une chaîne de caractères vide doit être fournie sous la forme `''` ou `""` ou bien s'il s'agit d'une liste une liste vide doit être fournie sous la forme `[]`).

## Paramètres sur les entrées et sorties

Paramètre | Type | Statut | Description
----------|------|--------|------------
`params_id` | string | Obligatoire | **Identification du jeu de paramètre.**<br>Il s'agit d'une chaîne de caractère quelconque qui identifie le jeu de paramètres défini.<br><br>_Exemple:_<br>```params_id = "Marseille"```
`input_dir` | string | Optionnel | **Chemin d'accès au dossier qui contient les données à traiter.**<br>Ce paramètre peut être utilisé si l'on a plusieurs fichiers de données à traiter et que l'on ne souhaite pas répéter pour chaque fichier le chemin d'accès. Si on ne souhaite pas l'utiliser, ce paramètre doit être une chaîne de caractères vide de la forme `''` ou `""`.<br><br>_Exemple:_<br>```input_dir = 'D:/data/2020-07-07 Données de points lumineux/Shapefiles'```
`input_file` | string list | Obligatoire | **Liste des fichiers à traiter durant le processus Lampyre.**<br>Il s'agit d'une liste de chaîne de caractères, chaque élément de cette liste représentant un fichier à traiter. Le nom de fichier peut inclure un wildcard (caractère *), auquel cas plusieurs fichiers peuvent être regroupés en une seule déclaration. La spécification du fichier peut inclure le chemin d'accès complet. Si ce dernier n'est pas fourni, soit le fichier de données est dans le même dossier que le script Lampyre (ce qui n'est pas conseillé), soit le paramètre `input_dir` doit être défini (qui spécifie le chemin d'accès de tous les fichiers à traiter).<br><br>_Exemple:_<br>```input_files = ['Bouc_Bel_Air_Pl.shp', 'Pelissanne_PL.shp', 'Saint_Martin_de_Crau_PL.shp']```
`output_file `| string | Optionnel | **Nom du fichier texte de sortie.**<br>Le nom du fichier de sortie peut être un simple nom de fichier, auquel cas il est créé dans le dossier où se trouve le script Lampyre. Il peut aussi inclure un chemin d'accès pour produire le fichier de sortie dans un autre dossier. Si ce paramètre est une chaîne vide, le nom du ou des fichiers d'entrée, spécifié à l'aide du paramètre `input_file`, est utilisé pour créer le ou les fichiers de sortie. Dans ce cas, la chaîne de caractère `lampyre_ `est ajoutée en tête du nom de fichier et l'extension `.txt` est utilisée. <br><br>_Exemple:_<br>```output_file = './marseille.txt'```
`town_file `| string | Optionnel | **Nom du fichier de sortie contenant la liste des communes.**<br>Si ce paramètre est non vide, la liste des communes trouvées durant le traitement est produite dans le fichier spécifié. Le format utilisé est le format numéro 4 utilisé par le logiciel de simulation de la pollution Otus.<br><br>_Exemple:_<br>```town_file = './liste_des_communes.txt'```

## Paramètres sur les communes

Paramètre | Type | Statut | Description
----------|------|--------|------------
`input_names` | list | Optionnel | **Noms et codes INSEE des communes correspondant aux fichiers d'entrée.**<br>Ce paramètre permet d'indiquer quels sont les noms des communes, ainsi que leurs codes INSEE, correspondant à chacun des fichiers d'entrée spécifiés dans le paramètre `input_files`. Il s'agit d'un paramètre optionnel puisque les fichiers d'entrée ne se rapportent pas nécessairement à une seule commune et qu'il existe d'autres méthodes pour identifier les communes auxquelles sont attachés les points lumineux. Chaque élément de la liste est constitué par une sous-liste avec deux éléments, le premier étant une chaîne de caractères avec le nom de la commune et le second étant une chaîne de caractères avec le code INSEE.<br><br>_Exemple:_<br>```input_names = [['Bouc-Bel-Air', '13015'], ['Pélissanne', '13069'], ['Saint-Martin-de-Crau', '13097']]```
`ignore_towns_name` | string list | Optionnel | **Liste des communes (identifiées à l'aide de leur nom) à ignorer durant le traitement des données.**<br>Il peut être utile d'ignorer les points lumineux de certaines communes dans le processus de traitement, et ce paramètre permet de spécifier ces communes à l'aide de leur nom. Si ce paramètre n'est pas utilisé, une liste vide `[]` doit être spécifiée.<br><br>_Exemple:_<br>```ignore_towns_name = [ 'Collat', "Saint-Ferréol-d'Auroure" ]```
`ignore_towns_insee` | string list | Optionnel | **Liste des communes (identifiées à l'aide de leur code INSEE) à ignorer durant le traitement des données.**<br>Il peut être utile d'ignorer les points lumineux de certaines communes dans le processus de traitement, et ce paramètre permet de spécifier ces communes à l'aide de leur code INSEE (qui est une chaîne de caractères et pas un entier). Si ce paramètre n'est pas utilisé, une liste vide `[]` doit être spécifiée.<br><br>_Exemple:_<br>```ignore_towns_insee = ['87202', '87143', '87118']```

## Paramètres sur le format d'entrée et le système de projection

Paramètre | Type | Statut | Description
----------|------|--------|------------
`input_format` | string | Obligatoire | **Définition du format d'entrée du ou des fichiers à traiter.**<br>Plusieurs formats d'entrée sont possibles:<br>- `XLS`: Format Excel<br>- `CSV`: Format texte avec un séparateur spécifique<br>- `DBF`: Format de base de données DBase<br>- `SHP`: Format shapefile<br>- `GPKG`: Format GeoPackage.<br>Pour les formats textuels XLS et CSV, la déclaration des colonnes doit être disponible en tête du fichier (ou bien après quelques lignes qui seront ignorées à l'aide du paramètre `input_ignore_lines`).<br><br>_Exemple:_<br>```input_format = 'SHP'```
`input_ignore_lines`| integer | Obligatoire | **Nombre de lignes à ignorer en tête du fichier.**<br>Pour les fichiers d'entrée au format XLS et CSV, il peut être nécessaire de supprimer un certain nombre de lignes en tête du fichier (jusqu'à la ligne de déclaration des colonnes). Ce paramètre est ignoré pour formats d'entrée autres que les formats XLS et CSV. Par défaut, si aucune ligne ne doit être ignorée, ce paramètre doit prendre la valeur `0`.<br><br>_Exemple:_<br>```input_ignore_lines = 2```
`source_crs` | string | Optionnel | **Spécification du système de projection utilisé dans le ou les fichiers d'entrée.**<br>Lampyre attend par défaut que la géolocalisation des points lumineux soit fournie dans le CRS EPSG:4326 (WGS 84). Si ce n'est pas le cas, il convient de spécifier le CRS utilisé pour géolocaliser les points lumineux dans le ou les fichiers d'entrée à l'aide de ce paramètre `source_crs`. La spécification du CRS source se fait selon la syntaxe `epsg:<nnnn>` (la casse est importante) où `<nnnn>` est le numéro normalisé du CRS (par exemple 2154 pour la projection Lambert 93). Le changement de projection est disponible pour les formats SHP, GPKG, CSV et XLS.<br><br>_Exemple:_<br>```source_crs = 'epsg:2154'```
`separator` | string | Obligatoire pour le format CSV | **Séparateur utilisé dans les fichiers d'entrée au format CSV.**<br>Lorsque le format CSV est utilisé pour les données d'entrée, il est nécessaire de spécifier le séparateur utilisé entre les différents champs. Pour les autres formats, ce paramètre est ignoré.<br><br>_Exemple:_<br>```separator = ';'```
`filter_remove` | string list | Optionnel | **Liste de valeurs pour filtrer les données d'entrée.**<br>Si l'on souhaite filtrer les données selon une colonne spécifique, il est possible de spécifier une liste de valeurs pour la colonne concernée à l'aide de ce paramètre. La colonne sur laquelle le filtre doit s'appliquer est définie à l'aide du paramètre `col_filter` (voir ci-dessous).<br><br>_Exemple:_<br>```filter_remove = ['ARM']```

## Paramètres de définition des colonnes

Paramètre | Type | Statut | Description
----------|------|--------|------------

