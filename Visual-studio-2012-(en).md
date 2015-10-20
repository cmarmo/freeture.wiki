This is a tutorial to configurate / generate a FreeTure project for Visual Studio 2012 on windows 64 bits. The first step aims to get FreeTure from Github. The second and the third, respectively to install Visual studio 2012 and cmake. Then libraries must be installed. Finally, the last step consists to generate FreeTure solution with cmake.

## 1) Get FreeTure
Two ways : Clone the project (`git clone https://github.com/fripon/freeture.git`) or download .zip
![](images/clone_freeture.jpg)

## 2) Donwload and install Visual Studio 2012
Download link is (e.g.) :  http://www.microsoft.com/en-US/download/details.aspx?id=34673

## 3) Donwload and install cmake
Donwload **cmake-3.2.1-win32-x86.exe** : http://www.cmake.org/download/  
During the installation, choose the option : **Add CMake to the system PATH for the current user**

## 4) Get dependencies.
For instance, create a new directory `C:/local`. It will contain the different libraries needed by FreeTure.

### 4.1. CFITSIO
1. Download cfitsio3370.zip : http://heasarc.gsfc.nasa.gov/fitsio/fitsio.html
![](images/cfitsio_webpage.jpg)
2. Create a directory `cfitsio ` in `C:/Local/`
3. Extract cfit3370.zip in`C:/Local/cfitsio/`
4. Update CMakeLists.txt as said on cfitsio website.
5. Create a directory `cfitsio.build` in `C:/Local/cfitsio/`
6. Open the Visual Studio Developer Command Prompt and go in `C:/Local/cfitsio/cfitsio.build/`
7. Execute the command :  `cmake.exe -G "Visual Studio 11 2012 Win64" ..`
8. Execute the command :  `cmake.exe --build . --config Release`
If the following error occurs: 
![](images/cfitsio_error.jpg)
Open the file C:/Local/cfit3370/simplerng.c with notepad++ (Edit -> EOL Conversion -> Convert in windows format)
![](images/eol_conversion.jpg)
9. Add in the environment variable path :  `C:\Local\cfit3370\cfitsio.build\Release\`
control panel -> System and security -> System -> Advanced system settings
10. Create a new environment variable : CFITSIO_INCLUDEDIR = C:\Local\cfit3370
11. Create a new environment variable : CFITSIO_LIBRARYDIR = C:\Local\cfit3370\cfitsio.build\Release

### 4.2. BOOST
1. Get the version 1.55 of boost : http://sourceforge.net/projects/boost/files/boost/1.55.0/
2. Get zlib : http://www.zlib.net/ and extract it in `C:/Local/`
![](images/zlib_webpage.jpg)
3. Open the Visual Studio Developer Command Prompt and go in `C:\Local\boost_1_55_0\boost_1_55_0\`
4. Execute`bootstrap.bat`
5. `b2 --toolset=msvc-11.0 architecture=x86 address-model=64 --with-thread --with-system --with-date_time --with-filesystem --with-log --with-program_options --with-iostreams --with-regex --with-serialization --with-chrono -sZLIB_SOURCE="C:\Local\zlib-1.2.8" --build-type=complete stage`
6. Create the environment variable `BOOST_INCLUDEDIR = C:\Local\boost_1_55_0\boost_1_55_0`
7. Create the environment variable `BOOST_LIBRARYDIR = C:\Local\boost_1_55_0\boost_1_55_0\stage\lib`

### 4.3. OPENCV
1. Download opencv : http://sourceforge.net/projects/opencvlibrary/files/opencv-win/2.4.10/
2. Execute and extract it in C:/Local/
![](images/opencv_extract.jpg)
1. Create the environment variable `OPENCV_DIR = C:\Local\opencv\build\`
2. Add to the environment variable path : `C:\Local\opencv\build\x64\vc11\bin`

### 4.4. PYLON
1. Download **"pylon 3.2.3 SDK for Windows 64 bit"** http://www.baslerweb.com/en/support/downloads/software-downloads?page=2 et installer.
2. Check that the following environment variables exist: PYLON_ROOT and PYLON_GENICAM.

### 4.5. IMAGING SOURCE
1. Download the SDK : http://www.theimagingsource.com/en_US/support/downloads/details/icimagingcontrol/
2. Create the environment variable `TIS_INCLUDEDIR = C:\Users\yoan\Documents\IC Imaging Control 3.4\classlib\include`
3. Create the environment variable `TIS_LIBRARYDIR = C:\Users\yoan\Documents\IC Imaging Control 3.4\classlib\x64\debug`
3. Add to the environment variable path: `C:\Users\yoan\Documents\IC Imaging Control 3.4\classlib\x64\debug`

### 4.6. OPENSSL
1. Precompiled openssl versions are available here : http://www.npcglib.org/~stathis/blog/precompiled-openssl/
2. Get for example the last version : openssl-1.0.1p-vs2012.7z 
3. Uncompress in C:/local  
4. Create OPENSSL_INCLUDEDIR environment variable with the value : C:/local/openssl-1.0.1p-vs2012/include
5. Create OPENSSL_LIBRARY_DIR environment variable with the value : C:/local/openssl-1.0.1p-vs2012/lib64

## 5) Generate FreeTure VS solution.
1. Reboot the computer to take account the modifications about environment variables.
2. Run cmake.
3. Indicate location of freeture's CMakeLists.txt (freeture/cmake/) in "Where is the source code". 
4. Create a build directory in the project ./freeture/ and indicate this location in "Where to build binaries"
![](images/cmake_add_source_and_binaries.jpg)
5. Click on "Configure" button and in the new windows, choose : "Visual Studio 11 2012 Win64". Click on the Finish button.
6. Generate the solution (Generate button). 
7. Go in the directory freeture/build to run freeture solution with visual studio 2012:
![](images/vs_freeture_solution.jpg)
8. In visual studio, set FreeTure (Solutions explorer) as startup project : right click on FreeTure -> Define as startup project.
9. Add videoInput library : 
Right click on FreeTure project -> Properties -> C/C++ -> Général -> In others include directories, add location of Github\freeture\libs\VI\include 
Right click on FreeTure project -> Properties -> Linker -> Input-> In additional dependencies, add location of Github\freeture\libs\VI\lib64\videoInputd.lib
9. Generate the project : 
![](images/vs_generate.jpg)
10. Add program's arguments. 
right click on FreeTure project -> Properties
![](images/vs_arguments.jpg)