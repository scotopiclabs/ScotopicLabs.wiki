Lampyre est un script Python 3 qui permet de traiter des données de points lumineux dans des formats variés et de produire en sortie les mêmes données dans un format normalisé.

# Principe

Le processus de traitement Lampyre doit est paramétré afin de décrire le format du ou des fichier à traiter en entrée. Ce paramétrage se fait au travers d'un fichier au format Python 3 où l'on déclare un certain nombre de variables (entiers, réels, chaînes de caractères, liste, etc.). Une fois ce fichier de paramètres défini, le script python est lancé depuis une ligne de commande en spécifiant en argument le nom du fichier de paramètres. Un fichier texte, dont le nom est spécifié dans le fichier de paramètres, est alors créé à l'issue du traitement. En cas de problème, des messages d'erreur ou d'avertissement sont émis dans la console.

# Syntaxe de lancement

Le traitement Lampyre doit être lancé depuis le dossier où se trouve le script `lampyre.py`. Le nom du fichier de paramètres, qui peut être quelconque au choix de l'utilisateur, doit posséder une extension `.py`. Le lancement de la commande se fait en spécifiant en unique argument du script le nom du fichier de paramètres sans indiquer l'extension `.py`. La syntaxe de lancement est donc:

`python lampyre.py <nom du fichier de paramètres>`

Par exemple, si l'on souhaite utiliser un fichier de paramètres `params_verdun.py`, le lancement du traitement se fait avec la commande suivante:

`python lampyre.py params_verdun`

# Syntaxe du fichier de paramètres

Les fichiers de paramètres doivent strictement se conformer à la syntaxe Python 3. Ils sont directement importés par le script Lampyre, et chaque paramètre peut donc être vu comme une variable globale Python.

## Paramètres généraux

Paramètre | Type | Statut | Description
----------|------|--------|------------
`ID` | String | Obligatoire | Identification du jeu de paramètre. Il s'agit d'une chaîne de caractère quelconque qui identifie le jeu de paramètres défini.

```
ID                 = "Drôme"                # Identification du jeu de paramètres
input_dir = ''                              # Dossier contenant les données
                                            # Tableau des fichiers à traiter
input_files = [
    'D:/DarkSkyLab/01 - Etudes/29 IPAMAC/a3 - Pilat/2020-06-17 Données points lumineux Drôme/Points lumineux Drôme.shp'
]
```