Ceci est un guide de configuration / génération du projet FreeTure pour Visual Studio 2012 / windows 64 bits. La première étape consiste à récupérer FreeTure depuis github. La deuxième et troisième, à respectivement installer Visual Studio 2012 et cmake. Ensuite il s'agit de récupérer les différentes librairies et enfin de générer la solution FreeTure avec cmake.

## 1) Récupérer FreeTure
Deux solutions: Cloner le projet (`git clone https://github.com/fripon/freeture.git`) ou télécharger son archive .zip
![](images/clone_freeture.jpg)

## 2) Télécharger et installer Visual Studio 2012
Lien de téléchargement :  http://www.microsoft.com/fr-fr/download/details.aspx?id=34673

## 3) Télécharger et installer cmake
Télécharger **cmake-3.2.1-win32-x86.exe** : http://www.cmake.org/download/  
Lors de l'installation, choisir l'option : **Add CMake to the system PATH for the current user**

## 4) Récupérer les dépendances
Créer par exemple un répertoire nommé `C:/local` dans lequel les différentes librairies seront regroupées.

### 4.1. CFITSIO
1. Télécharger cfitsio3370.zip : http://heasarc.gsfc.nasa.gov/fitsio/fitsio.html
![](images/cfitsio_webpage.jpg)
2. Créer un répertoire `cfitsio `dans `C:/Local/`
3. Décompresser cfit3370.zip dans `C:/Local/cfitsio/`
4. Mettre à jour le fichier CMakeLists.txt comme indiqué sur le site de cfitsio.
5. Créer un répertoire `cfitsio.build` dans `C:/Local/cfitsio/`
6. Ouvrir l'invite de commandes développeur pour VS2012 et se placer dans `C:/Local/cfitsio/cfitsio.build/`
7. Exécuter la commande :  `cmake.exe -G "Visual Studio 11 2012 Win64" ..`
8. Exécuter la commande :  `cmake.exe --build . --config Release`
Si une erreur apparaît : 
![](images/cfitsio_error.jpg)
Ouvrir le fichier C:/Local/cfit3370/simplerng.c avec notepad++ (Edition -> Convertir les sauts de ligne -> Convertir en Format Windows)
![](images/eol_conversion.jpg)
9. Ajouter dans la variable d'environnement path :  `C:\Local\cfit3370\cfitsio.build\Release\`
Panneau de configuration -> Système et sécurité -> Système -> Paramètres système avancés
10. Créer une nouvelle variable d'environnement : CFITSIO_INCLUDEDIR = C:\Local\cfit3370
11. Créer une nouvelle variable d'environnement : CFITSIO_LIBRARYDIR = C:\Local\cfit3370\cfitsio.build\Release

### 4.2. BOOST
1. Récupérer la version 1.55 de boost : http://sourceforge.net/projects/boost/files/boost/1.55.0/
2. Récupérer zlib : http://www.zlib.net/ et extraire dans `C:/Local/`
![](images/zlib_webpage.jpg)
3. Ouvrir l'invite de commandes développeur pour VS2012 et se placer dans `C:\Local\boost_1_55_0\boost_1_55_0\`
4. Exécuter `bootstrap.bat`
5. `b2 --toolset=msvc-11.0 architecture=x86 address-model=64 --with-thread --with-system --with-date_time --with-filesystem --with-log --with-program_options --with-iostreams --with-regex --with-serialization --with-chrono -sZLIB_SOURCE="C:\Local\zlib-1.2.8" --build-type=complete stage`
6. Créer la variable d'environnement `BOOST_INCLUDEDIR = C:\Local\boost_1_55_0\boost_1_55_0`
7. Créer la variable d'environnement `BOOST_LIBRARYDIR = C:\Local\boost_1_55_0\boost_1_55_0\stage\lib`

### 4.3. OPENCV
1. Télécharger opencv : http://sourceforge.net/projects/opencvlibrary/files/opencv-win/2.4.10/
2. Exécuter et extraire dans C:/Local/
![](images/opencv_extract.jpg)
1. Créer la variable d'environnement `OPENCV_DIR = C:\Local\opencv\build\`
2. Ajouter à la variable d'environnement path : `C:\Local\opencv\build\x64\vc11\bin`

### 4.4. PYLON
1. Télécharger **"pylon 3.2.3 SDK for Windows 64 bit"** http://www.baslerweb.com/en/support/downloads/software-downloads?page=2 et installer.
2. Vérifier que les variables d'environnements PYLON_ROOT et PYLON_GENICAM existent bien.

### 4.5. IMAGING SOURCE
1. Télécharger le SDK : http://www.theimagingsource.com/fr_FR/support/downloads/details/icimagingcontrol/
2. Créer une variable d'environnement `TIS_INCLUDEDIR = C:\Users\yoan\Documents\IC Imaging Control 3.4\classlib\include`
3. Créer une variable d'environnement `TIS_LIBRARYDIR = C:\Users\yoan\Documents\IC Imaging Control 3.4\classlib\x64\debug`
3. Ajouter à la variable d'environnement path : `C:\Users\yoan\Documents\IC Imaging Control 3.4\classlib\x64\debug`

### 4.6. OPENSSL
1. Des versions précompilées d'openssl sont disponibles à cette adresse : http://www.npcglib.org/~stathis/blog/precompiled-openssl/
2. Télécharger la dernière version : openssl-1.0.1p-vs2012.7z à ce jour.
3. Décompresser dans C:/local
4. Créer la variable d'environnement OPENSSL_INCLUDEDIR avec pour chemin C:/local/openssl-1.0.1p-vs2012/include
5. Créer la variable d'environnement OPENSSL_LIBRARY_DIR avec pour chemin C:/local/openssl-1.0.1p-vs2012/lib64

## 5) Générer la solution FreeTure.
1. Après avoir créé/modifié différentes variables d'environnements, redémarrez l'ordinateur.
2. Lancer cmake.
3. Indiquer le chemin où se trouve le fichier CMakeLists.txt de freeture (freeture/cmake/) dans "Where is the source code". 
4. Créer un répertoire build dans le projet ./freeture/ et indiquer ce chemin dans "Where to build binaries"
![](images/cmake_add_source_and_binaries.jpg)
5. Cliquer sur le bouton "Configure" en bas de l'interface et choisir dans la liste déroulante de la nouvelle fenêtre : "Visual Studio 11 2012 Win64". Cliquer sur le bouton Finish.
6. Générer la solution (bouton Generate). 
7. Aller dans le répertoire freeture/build pour lancer la solution freeture avec visual studio 2012:
![](images/vs_freeture_solution.jpg)
8. Dans visual studio, définir FreeTure (dans l'explorateur de solutions) comme projet de démarrage : clique droit sur FreeTure -> Définir comme projet de démarrage.
9. Ajout de videoInput : 
Clic droit sur le projet FreeTure -> Propriétés-> C/C++ -> Général -> Dans autres répertoires includes, ajouter le répertoire qui contient videoInput.h :  Github\freeture\libs\VI\include . Ajouter le .lib de videoInput en faisant un clic droit sur le projet FreeTure -> Propriétés-> Editeur de liens -> Entrée-> Dans dépendances supplémentaires, ajouter :  Github\freeture\libs\VI\lib64\videoInputd.lib

9. Générer le projet : 
![](images/vs_generate.jpg)
10. Ajouter des arguments en entrée du programme. 
Clique droit sur le projet FreeTure -> Propriétés
![](images/vs_arguments.jpg)