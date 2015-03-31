**Downloading `FreeTure`**

The `FreeTure` source code is available from [github](https://github.com/fripon/freeture)

**Linux systems**

Before starting installation take a look on FreeTure [dependencies](FreeTure-Dependencies).

* From sources

1. Get freeture-X.X.tar.gz from the [Release](https://github.com/fripon/freeture/releases) section, then go to step 2, or directly [cloning the development](https://github.com/fripon/freeture.git) version then go to step 3.

2. Extract files from the archive : `tar-xzvf freeture-X.X.tar.gz`

3. `cd freeture`

4. `sh bootstrap.sh `

5. `./configure`

6. `make`

7. if you have sudo privileges `sudo make install`

8. or just run freeture from src/ : `./freeture`

* From debian package

`sudo dpkg -i freeture-X.X-X_amd64.deb`

**Windows systems**

Windows package is not yet available. Please refer to [instructions for developers](Developer-Guide) under Windows.