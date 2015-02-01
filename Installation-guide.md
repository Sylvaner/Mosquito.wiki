# English
## Automatic installation
Works on debian-based and redhat-based distributions.

Download files with git : 

```
git clone git://github.com/Sylvaner/Mosquito
```

Launch the setup as super-user and answer the questions :

```
sudo ./setup.py
```

## Manual installation
If automatic installation don't work, you can install it manually.

### Dependencies : 
* python3
* nodejs
* npm
* pip3
* mysql-server

**apt-get command**

```
apt-get install python3 nodejs npm python3-pip mysql-server
```

**yum command**

```
yum install python3 nodejs npm python3-pip mysql-server
```

### Python3 dependencies : 
* pymysql
* mutagen

**pip command**

```
pip3 install pymysql
pip3 install mutagen
```

### NodeJS dependencies : 
* async
* body-parser
* express
* i18n
* mysql
* socket.io
* jade

**npm command**

```
npm install
```

or

```
npm install async
npm install body-parser
npm install express
npm install i18n
npm install mysql
npm install socket.io
npm install jade
```

If you get some errors, add option `--no-bin-links`

### Create config file

```
mkdir config
touch config/config.json
```

Edit `config.json` and add the following content :  

```
{
    "supportedFiles": [
        "mp3",
        "flac",
        "ogg"
    ],
    "locale": "en",
    "localesDirectory": "/locales",
    "listenPort": "8080",
    "user": "YOUR_MYSQL_USER",
    "password": "YOUR_MYSQL_PASSWORD",
    "database": "YOUR_MYSQL_DATABASE",
    "host": "YOUR_MYSQL_HOST",
    "filesLimit": "2000",
    "theme": "default"
}
```

### Install database

Launch database installation script : 

```
./install/db_install.sh HOST USER PASSWORD DATABASE
```

### First launch

Go on settings in the top right corner, fill the path to your music library et launch the update.

# Français
## Installation automatique
Fonctionne sur les distributions basées sur Debian et RedHat.

Téléchargez les fichiers depuis git :

```
git clone git://github.com/Sylvaner/Mosquito
```

Lancez le setup avec les droits administrateurs et répondez aux questions : 

```
sudo ./setup.py
```

## Installation manuelle
Si l'installation automatic ne fonctionne pas, vous pouvez faire une installation manuelle.

### Dépendances :  
* python3
* nodejs
* npm
* pip3
* mysql-server

**Commande apt-get**

```
apt-get install python3 nodejs npm python3-pip mysql-server
```

**Commande yum**

```
yum install python3 nodejs npm python3-pip mysql-server
```

### Dépendances de Python3 : 
* pymysql
* mutagen

**pip command**

```
pip3 install pymysql
pip3 install mutagen
```

### Dépendances de NodeJs : 
* async
* body-parser
* express
* i18n
* mysql
* socket.io
* jade

**npm command**

```
npm install
```

Ou

```
npm install async
npm install body-parser
npm install express
npm install i18n
npm install mysql
npm install socket.io
npm install jade
```

Si vous rencontrez des erreurs, ajoutez l'option `--no-bin-links`

### Créer le fichier de configuration

```
mkdir config
touch config/config.json
```

Modifiez le fichier `config.json` et ajoutez le contenu suivant : 

```
{
    "supportedFiles": [
        "mp3",
        "flac",
        "ogg"
    ],
    "locale": "fr",
    "localesDirectory": "/locales",
    "listenPort": "8080",
    "user": "YOUR_MYSQL_USER",
    "password": "YOUR_MYSQL_PASSWORD",
    "database": "YOUR_MYSQL_DATABASE",
    "host": "YOUR_MYSQL_HOST",
    "filesLimit": "2000",
    "theme": "default"
}
```

### Installation de la base de données

Lancez le script d'installation de la base de données : 

```
./install/db_install.sh HOST USER PASSWORD DATABASE
```

### Premier lancement

Allez dans les préférences dans le coin en haut à droite, remplissez le chemin où se trouve votre bibliothèque et lancer la mise à jour.
