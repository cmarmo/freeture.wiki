Ceci est un guide de configuration et de génération du projet FreeTure pour Visual Studio 2012 / windows 64 bits. La première étape consiste à récupérer FreeTure depuis github. La deuxième et troisième, à respectivement installer Visual Studio 2012 et cmake. Ensuite il s'agit de récupérer les différentes librairies et enfin effectuer quelques dernières configurations avant de pouvoir compiler et exécuter FreeTure.

## 1) Récupérer FreeTure
Deux solutions: Cloner le projet (`git clone https://github.com/fripon/freeture.git`) ou télécharger son archive .zip

![](images/clone_freeture.jpg)

## 2) Télécharger et installer Visual Studio 2012
Lien de téléchargement :  http://www.microsoft.com/fr-fr/download/details.aspx?id=34673

## 3) Télécharger et installer cmake
Lien de téléchargement : http://www.cmake.org/download/  
Lors de l'installation, choisir l'option : **Add CMake to the system PATH for the current user**

## 4) Récupérer les dépendances
Créer par exemple un répertoire nommé C:/local dans lequel les différentes librairies seront regroupées.

### 4.1. CFITSIO
1. Télécharger cfitsio3370.zip : http://heasarc.gsfc.nasa.gov/fitsio/fitsio.html
![](images/cfitsio_webpage.jpg)
2. Créer un répertoire cfitsio dans C:/Local/
3. Décompresser cfit3370.zip dans C:/Local/cfitsio/
4. Mettre à jour le fichier CMakeLists.txt comme indiqué sur le site de cfitsio.
5. Créer un répertoire cfitsio.build dans C:/Local/cfitsio/
6. Ouvrir l'invite de commandes développeur pour VS2012 et se placer dans C:/Local/cfitsio/cfitsio.build/
7. Exécuter la commande :  `cmake.exe -G "Visual Studio 11 2012 Win64" ..`
8. Exécuter la commande :  `cmake.exe --build . --config Release`
Si une erreur apparaît : 
![](images/cfitsio_error.jpg)
Ouvrir le fichier C:/Local/cfit3370/simplerng.c avec notepad++ (Edition -> Convertir les sauts de ligne -> Convertir en Format Windows)
![](images/eol_conversion.jpg)
9. Copier fitsio.h et longnam.h situé dans C:\Local\cfit3370\, vers C:\Local\cfit3370\cfitsio.build\Release\
10. Ajouter dans la variable d'environnement Path :  C:\Local\cfit3370\cfitsio.build\Release\
Panneau de configuration -> Système et sécurité -> Système -> Paramètres système avancés

### 4.2. BOOST
1. Récupérer la version 1.55 de boost : http://sourceforge.net/projects/boost/files/boost/1.55.0/
2. Récupérer zlib : http://www.zlib.net/ et extraire dans C:/Local/
![](images/zlib_webpage.jpg)
3. Ouvrir l'invite de commandes développeur pour VS2012 et se placer dans C:\Local\boost_1_55_0\boost_1_55_0\
4. Exécuter `bootstrap.bat`
5. `b2 --toolset=msvc-11.0 architecture=x86 address-model=64 --with-thread --with-system --with-date_time --with-filesystem --with-log --with-program_options --with-iostreams --with-regex --with-serialization --with-chrono -sZLIB_SOURCE="C:\Local\zlib-1.2.8" --build-type=complete stage`
6. Ajouter les variables d'environnements : **BOOST_INCLUDEDIR : C:\Local\boost_1_55_0\boost_1_55_0**
 **BOOST_LIBRARYDIR : C:\ Local\boost_1_55_0\boost_1_55_0\stage\lib**

### 4.3. OPENCV
1. Télécharger opencv
1. Ajouter en variable d'environnement : 
OPENCV_DIR = C:\Local\opencv\build\
2. Ajouter à la variable d'environnement path : C:\Local\opencv\build\x64\vc11\bin

### 4.4. PYLON
1. Télécharger **"pylon 3.2.3 SDK for Windows 64 bit"** http://www.baslerweb.com/en/support/downloads/software-downloads?page=2
2. Si ils n'y sont pas, ajouter les variables d'environnements : PYLON_ROOT = C:\Program Files\Basler\pylon 3.2\pylon
PYLON_GENICAM = C:\Program Files\Basler\pylon 3.2\genicam

### 4.5. IMAGING SOURCE
1. Télécharger le SDK : http://www.theimagingsource.com/fr_FR/support/downloads/details/icimagingcontrol/

## 5) Dernières configurations
1. Après avoir ajouter les différentes variables globales, redémarrer l'ordinateur.
2. Lancer cmake et indiquer le chemin où se trouve le fichier CMakeLists.txt de freeture (freeture/cmake/). Créer un répertoire build dans le projet freeture et indiquer ce chemin dans "Where to build binaries"
![](images/cmake_add_source_and_binaries.jpg)

Cliquer sur le bouton "Configure" en bas de l'interface et choisir dans la liste déroulante de la nouvelle fenêtre : "Visual Studio 11 2012 Win64". Cliquer sur le bouton Finish, puis  sur le bouton "Generate". Aller dans le repertoire build pour lancer la solution freeture avec visual studio 2012.

Dans visual studio, définir FreeTure (dans l'explorateur de solutions) comme projet de démarrage : clique droit sur FreeTure -> Définir comme projet de démarrage.

3. Pour le moment, des derniers ajustements sont encore nécessaires pour que la compilation se passe bien : 

Dans l'explorateur de solutions -> Clique droit sur FreeTure -> Propriétés -> Editeur de liens -> Général ->Répertoires de biblitothèques supplémentaires : 
- Ajouter le repertoire des librairies de pylon : C:\Program Files\Basler\pylon 3.2\lib\x64
- Ajouter le répertoire des libraries d'Imaging source : C:\Users\yoan\Documents\IC Imaging Control 3.4\classlib\x64\debug
- Ajouter le repertoire des librairies de boost :  C:\Local\boost_1_55_0\boost_1_55_0\stage\lib
Dans l'explorateur de solutions -> Clique droit sur FreeTure -> Propriétés -> Editeur de liens -> entrée ->Dépendances supplémentaires : 
- Ajouter : TIS_UDSHL10d_x64.lib
Dans l'explorateur de solutions -> Clique droit sur FreeTure -> Propriétés -> C/C++ -> Général -> Autres répertoires include :
- Ajouter le chemin des includes de imaging source : C:\Users\yoan\Documents\IC Imaging Control 3.4\classlib\include 

4. Générer le projet : 
![](images/vs_generate.jpg)

5. Ajouter des arguments en entrée du programme
Clique droit sur le projet FreeTure -> Propriétés
![](images/vs_arguments.jpg)