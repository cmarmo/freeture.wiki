* **Which version of FreeTure is installed ?**

`freeture -v` or `freeture --version`

* **How to get help informations ?**

`freeture -h` or `freeture --help`

![](https://github.com/fripon/freeture/blob/master/wiki/freeture_help.jpg)

* **Which mode to use ?**

By running the following command, available modes with FreeTure are printed.
`freeture`

![](https://github.com/fripon/freeture/blob/master/wiki/freeture.jpg)

* **Which mode with which options ?**

Four modes are available with FreeTure. The third mode is the main one.

**MODE 1 : List availables GigE cameras**

`freeture -m 1`

![](https://github.com/fripon/freeture/blob/master/wiki/freeture_mode_1.png)

**MODE 2 : Check and print parameters of the configuration file**

This mode check if the parameters values in the configuration file are correct or not. It also print the parameters. The -c option need to be used if the configuration file is not in the default location (/usr/share/freeture/configuration.cfg) The others options have no effects on this second mode.

`freeture -m 2 -c /home/fripon/configuration.cfg`

**MODE 3 : Run meteor detection process / stacking process**

This mode runs the meteor detection process and/or the stack process. It depends of the parameters setted in the configuration file. The -c option need to be used if the configuration file is not in the default location (/usr/share/freeture/configuration.cfg). The -t option can be used to define an execution time (in seconds) of freeture in mode 3. If it's not defined, freeture runs indefinitely. The others options have no effects on this third mode.

`freeture -m 2 -t 3600 -c /home/fripon/configuration.cfg`