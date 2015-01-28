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

**MODE 4 : Single capture**

This mode can be used to make a single capture with a GigE camera. The option --camtype specifies the type of camera to use. By default it's a Basler camera.  Note that if Aravis SDK is used under Linux, this option is not really usefull because it detects GigE cameras from different constructors. If there are several cameras availables, the first one is selected by default. If you want to select  the second or the third, you have to use --id option. The id of a given camera is printed in the first freeture mode : [ID].

The option -d or --bitdepth can be used to set the single acquisition format. 8 for 8 bits (MONO_8), 12 for 12 bits(MONO_12). By default, the format is MONO_8. The options --bmp, --fits are used to save the single acquisition.  If -p or --savepath is not used, the single acquisition is saved in the current location. The option --display can be set to true in order to display the grabbed frame. The -g or --gain has to be used to set the gain. The -e or --exposure has to be used to set the exposure time.

Examples :

Acquisition on the first available device in MONO_8 with display the grabbed frame :

`freeture -m 4 -g 400 -e 100 --display true`

Acquisition on the second available device in MONO_12 with display the grabbed frame and by saving it in fits at the location /home/fripon/cap/ :

`freeture -m 4 -g 400 -e 100 --display true -d 12 -id 1 --fits true -p /home/fripon/cap/`