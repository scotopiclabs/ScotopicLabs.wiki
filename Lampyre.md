Lampyre est un script Python 3 qui permet de traiter des données de points lumineux dans des formats variés et de produire en sortie les mêmes données dans un format normalisé.

# Principe

Le processus de traitement Lampyre doit est paramétré afin de décrire le format du ou des fichier à traiter en entrée. Ce paramétrage se fait au travers d'un fichier au format Python 3 où l'on déclare un certain nombre de variables (entiers, réels, chaînes de caractères, liste, etc.). Une fois ce fichier de paramètres défini, le script python est lancé depuis une ligne de commande en spécifiant en argument le nom du fichier de paramètres. Un fichier texte, dont le nom est spécifié dans le fichier de paramètres, est alors créé à l'issue du traitement. En cas de problème, des messages d'erreur ou d'avertissement sont émis dans la console.

# Syntaxe de lancement

Le traitement Lampyre doit être lancé depuis le dossier où se trouve le script `lampyre.py`. Le nom du fichier de paramètres, qui peut être quelconque au choix de l'utilisateur, doit posséder une extension `.py`. Le lancement de la commande se fait en spécifiant en unique argument du script le nom du fichier de paramètres sans indiquer l'extension `.py`. La syntaxe de lancement est donc:

`python lampyre.py <nom du fichier de paramètres>`

Par exemple, si l'on souhaite utiliser un fichier de paramètres `params_verdun.py`, le lancement du traitement se fait avec la commande suivante:

`python lampyre.py params_verdun`

# Syntaxe du fichier de paramètres

Les fichiers de paramètres doivent strictement se conformer à la syntaxe Python 3. Ils sont directement importés par le script Lampyre, et chaque paramètre peut donc être vu comme une variable globale Python. Les noms des paramètres sont systématiquement en minuscules. 

## Paramètres généraux

Paramètre | Type | Statut | Description
----------|------|--------|------------
`params_id` | string | Obligatoire | Identification du jeu de paramètre.<br>Il s'agit d'une chaîne de caractère quelconque qui identifie le jeu de paramètres défini.<br>_Exemple:_<br>```params_id = "Marseille"```
`input_dir` | string | Optionnel | Chemin d'accès au dossier qui contient les données à traiter.<br>Ce paramètre peut être utilisé si l'on a plusieurs fichiers de données à traiter et que l'on ne souhaite pas répéter pour chaque fichier le chemin d'accès. Si on ne souhaite pas l'utiliser, ce paramètre doit être une chaîne de caractères vide de la forme `''` ou `""`.<br>_Exemple:_<br>```input_dir = 'D:/data/2020-07-07 Données de points lumineux/Shapefiles'```
`input_file` | string list | Obligatoire | Liste des fichiers à traiter durant le processus Lampyre.<br>Il s'agit d'une liste de chaîne de caractères, chaque élément de cette liste représentant un fichier à traiter (les wildcards ne sont pas admis). La spécification du fichier peut inclure le chemin d'accès complet. Si ce dernier n'est pas fourni, soit le fichier de données est dans le même dossier que le script Lampyre (ce qui n'est pas conseillé), soit le paramètre `input_dir` doit être défini (qui spécifie le chemin d'accès de tous les fichiers à traiter).<br>_Exemple:_<br>```input_files = [<br>	'Bouc_Bel_Air_Pl.shp',<br>	'Pelissanne_PL.shp',<br>	'Saint_Martin_de_Crau_PL.shp'<br>]```
`input_names` | list | Optionnel | Noms et codes INSEE des communes correspondant aux fichiers d'entrée.<br>Ce paramètre permet d'indiquer quels sont les noms des communes, ainsi que leurs codes INSEE, correspondant à chacun des fichiers d'entrée spécifiés dans le paramètre `input_files`. Il s'agit d'un paramètre optionnel puisque les fichiers d'entrée ne se rapportent pas nécessairement à une seule commune et qu'il existe d'autres méthodes pour identifier les communes auxquelles sont attachés les points lumineux. Chaque élément de la liste est constitué par une sous-liste avec deux éléments, le premier étant une chaîne de caractères avec le nom de la commune et le second étant une chaîne de caractères avec le code INSEE.

_Exemple:_
```
params_id          = "Marseille"            # Identification du jeu de paramètres
                                            # Dossier contenant les données
input_dir          = 'D:/data/2020-07-07 Données de points lumineux/Shapefiles'
                                            # Tableau des fichiers à traiter
input_files = [
	'Bouc_Bel_Air_Pl.shp',
	'Pelissanne_PL.shp',
	'Saint_Martin_de_Crau_PL.shp'
]
input_names = [
	['Bouc-Bel-Air', '13015'],
	['Pélissanne', '13069'],
	['Saint-Martin-de-Crau', '13097']
]
```