Ceci est un guide de configuration et de génération du projet FreeTure pour Visual Studio 2012 / windows 64 bits. La première étape consiste à récupérer FreeTure depuis github. La deuxième et troisième, à respectivement installer Visual Studio 2012 et cmake. Ensuite il s'agit de récupérer les différentes librairies et enfin effectuer quelques dernières configurations avant de pouvoir compiler et exécuter FreeTure.

## 1) Récupérer FreeTure
Deux solutions: Cloner le projet (**_git clone https://github.com/fripon/freeture.git_**) ou télécharger son archive .zip

![](images/clone_freeture.jpg)

## 2) Télécharger et installer Visual Studio 2012
Lien de téléchargement :  http://www.microsoft.com/fr-fr/download/details.aspx?id=34673

## 3) Télécharger et installer cmake
Lien de téléchargement : http://www.cmake.org/download/  
Lors de l'installation, choisir l'option : Add CMake to the system PATH for the current user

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
7. Exécuter la commande :  _**cmake.exe -G "Visual Studio 11 2012 Win64" ..**_
8. Exécuter la commande :  _**cmake.exe --build . --config Release**_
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
4. Exécuter _**bootstrap.bat**_
5. _**b2 --toolset=msvc-11.0 architecture=x86 address-model=64 --with-thread --with-system --with-date_time --with-filesystem --with-log --with-program_options --with-iostreams --with-serialization --with-chrono -sZLIB_SOURCE="C:\Local\zlib-1.2.8" --build-type=complete stage**_
6. Ajouter les variables d'environnements :
BOOST_INCLUDEDIR : C:\Local\boost_1_55_0\boost_1_55_0
BOOST_LIBRARYDIR : C:\ Local\boost_1_55_0\boost_1_55_0\stage\lib

### 4.3. OPENCV

### 4.4. PYLON

### 4.5. IMAGING SOURCE

## 5) Dernières configurations