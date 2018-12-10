**Downloading `FreeTure`**

The `FreeTure` source code is available from [github](https://github.com/cmarmo/freeture)

**Linux systems**

Before starting installation take a look on FreeTure [dependencies](FreeTure-Dependencies).

* From sources

1. Get freeture-X.X.tar.gz from the [Release](https://github.com/cmarmo/freeture/releases) section, then go to step 2, or directly [cloning the development](https://github.com/cmarmo/freeture.git) version then go to step 3.

2. Extract files from the archive : `tar-xzvf freeture-X.X.tar.gz`

3. `cd freeture`

4. `./autogen.sh`

5. `./configure`

6. `make`

7. if you have sudo privileges `sudo make install`

8. or just run freeture from src/ : `./freeture`

**NOTA BENE**

`FreeTure` depends on the [Aravis](https://wiki.gnome.org/Projects/Aravis) library, that is not yet distributed in official linux distributions. When configuring `FreeTure` you may need to specify Aravis flags by hand. This is possible using the following command:

`./configure ARV_CFLAGS='-I<custom_aravis_include_dir>' ARV_LIBS='-L<custom_aravis_lib_dir> -laravis-0.6 -lm'`

Note that aravis-0.6 is now available for [Debian sid](https://packages.debian.org/sid/aravis-tools)

**Windows systems**

Execute freeture-X.X.exe

1. ![](images/winstaller-1.jpg)

2. ![](images/winstaller-2.jpg)

3. ![](images/winstaller-3.jpg)

4. ![](images/winstaller-4.jpg)

5. ![](images/winstaller-5.jpg)

6. ![](images/winstaller-6.jpg)

### To start to use freeture on windows, open a command prompt and type "freeture" with some options.  (if the checkbox on the step 4 of the installation has been checked)