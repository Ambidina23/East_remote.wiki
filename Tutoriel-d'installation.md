**Prérequis** : Assurez vous d’avoir ces éléments sur le poste hôte

Windows
- Visual Studio 2013 (Express fonctionne)
- Python (v2.7.3 recommandé, v3.x.x n’est pas supporté).

Mac
- Xcode Command Line Tools.

Linux
- Python (v2.7 recommandé, v3.x.x n’est pas supporté).
- Un compilateur C/C++ comme GCC.
- libxtst-dev et libpng++-dev (`sudo apt-get install libxtst-dev libpng++-dev`).

Pour tout OS
- Installation de node-gyp : 
<br> `npm install -g node-gyp` 
<br> `node-gyp rebuild`
<br>

**Étape 1** : Installation du serveur Node.js  et les modules nécessaires
- Télécharger et installer la dernière version de node.js 
- Ouvrir une invite de commande
- Écrire les commandes suivantes : 
<br> `npm install express` 
<br> `npm install socket.io` 
<br> `npm install multer` 
<br> `npm install robotjs` 

**Étape 2** : Lancement de East Remote sur ordinateur
- Ouvrir une invite de commande et rentrer dans le répertoire du projet  ..\East_remote
- Écrire la commande suivante : node app.js
- Ouvrir le navigateur web et rentrer l'URL localhost:8080
> NB : Si la présentation ne réagit pas lors de l'utilisation, il faut remplacer localhost par l'IP du poste hôte (exemple : 192.168.1.62:8080).

**Étape 3** : Lancement de East Remote sur l’appareil mobile
- Ouvrir le navigateur web et rentrer l'IP du poste hôte avec le port 8080 (exemple : 192.168.1.62:8080)

