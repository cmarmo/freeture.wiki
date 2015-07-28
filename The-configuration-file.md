The file configuration.cfg is mainly made for the mode 3 of FreeTure (meteor detection mode).


##INPUT DEVICE

- **CAMERA_TYPE**
There are for now 4 available values for this parameter:
  * `BASLER_GIGE` to grab frames from a Basler camera.
  * `DMK_GIGE` to grab frames from a DMK camera.
  * `FRAMES` to provide frames to freeture by reading a set of recorded fits frames from a directory.
  * `VIDEO` to provide frames to freeture by reading a prerecorded video.

- **CAMERA_ID**
If there are several available GigE camera, this parameter can be used to select the wanted device.
The device ID can be known by running freeture in mode 1.

- **INPUT_VIDEO_PATH**
If `CAMERA-TYPE` is `VIDEO`, the path of the video has to be defined here.

- **INPUT_FRAMES_DIRECTORY_PATH**
If `CAMERA-TYPE` is `FRAMES`, the path of the fits frames has to be defined here.

##ACQUISITION PARAMETERS
- **ACQ_FPS**
Acquisition frequency if `CAMERA_TYPE` is a GigE camera.

- **ACQ_BIT_DEPTH**
Acquisition format if `CAMERA_TYPE` is a GigE camera. Possible values are `MONO_8` or `MONO_12`

- **ACQ_MASK_ENABLED**
Use mask to accelerate detection process and avoid false detections in some image's areas.

- **ACQ_MASK_PATH**
Path of the mask to apply on each frame for the detection process.

- **ACQ_BUFFER_SIZE**
Size of the buffer which keep `n` last frames in memory. Size in seconds.

- **ACQ_NIGHT_EXPOSURE**
Exposure time value to use during night.

- **ACQ_NIGHT_GAIN**
Gain value to use during night.

- **ACQ_DAY_EXPOSURE**
Exposure time value to use during daytime.

- **ACQ_DAY_GAIN**
Gain value to use during daytime.

- **EPHEMERIS_ENABLED**
Use auto-computation of sun ephemeris.

- **SUN_HORIZON_1**
Value in degree. Define the height of the sun at the horizon where we want to consider the start of sunrise and the end of sunset.

- **SUN_HORIZON_2**
Value in degree. Define the height of the sun at the horizon where we want to consider the end of sunrise and the start of sunset.

- **SUNRISE_TIME**
If EPHEMERIS_ENABLED parameter is disabled, this sunrise time will be used.
Value : "HH:MM" format

- **SUNSET_TIME**
If EPHEMERIS_ENABLED parameter is disabled, this sunset time will be used.
Value : "HH:MM" format

- **SUNRISE_DURATION**
Duration of the sunrise after the time define in SUNRISE_TIME.

- **SUNSET_DURATION**
Duration of the sunset after the time define in SUNSET_TIME.

- **EXPOSURE_CONTROL_FREQUENCY**
Define the interval time between exposure control. Exposure time is auto adjusted during sunrise and sunset.
Value : Integer (seconds)

- **EXPOSURE_CONTROL_SAVE_IMAGE**
Save jpeg image at each adjustment of exposure time.


## REGULAR CAPTURES

- **ACQ_REGULAR_CAPTURE**
Enable or disable regular capture of images.

- **ACQ_REGULAR_MODE**
There are three available modes : DAY, NIGHT, DAYNIGHT
 * `DAY` Images are only regularly captured form start of dawn until end of twilight.
 * `NIGHT` Images are only regularly captured from end of twilight until start of dawn.
 * `DAYNIGHT` Images are always regularly captured.

- **ACQ_REGULAR_CFG**
Define configuration of regular captures.
Format : HHhMMmSSsEEeGGgFFfNn
h,m,s,e,g,f,n are required separators. It respectively means hours, minutes, seconds, exposure, gain, format, repetition. HH, MM, SS, EE, GG, FF(8 or 12), N are the values.

- **ACQ_REGULAR_OUPUT**
Format ouput of regular captures. Possible values are 
 * `JPEG`
 * `FITS`

## SCHEDULED CAPTURES

- **ACQ_SCHEDULE_ENABLED** 
Enable (true) or disable (false) scheduled acquisition. The format used is HHhMMmSSsEEeGGgFFfNn. h,m,s,e,g,f,n are required separators. It respectively means hours, minutes, seconds, exposure, gain, format, repetition. HH, MM, SS, EE, GG, FF(8 or 12), N are the values. Between several scheduled acquisition, the separator "," must be used.
Example in configuration.cfg : 
ACQ_SCHEDULE = 23h10m00s10000000e300g12f1n,
02h10m00s1000000e300g12f1n,
>04h10m00s5000000e300g8f2n

## DETECTION PARAMETERS

- **DET_ENABLED**
Enable (`true`) or disable (`false`) detection process.

- **DET_METHOD**
Choose a detection method. For now, there is just one : `TEMPORAL_MTHD`

- **DET_SAVE_FITS3D**
Enable (`true`) or disable (`false`) to save fits3D for a detected event.

- **DET_SAVE_FITS2D**
Enable (`true`) or disable (`false`) to save fits2D for each frame of a detected event.

- **DET_SAVE_BMP**
Enable (`true`) or disable (`false`) to save bitmap for each frame of a detected event.

- **DET_SAVE_AVI**
Enable (`true`) or disable (`false`) to save `.avi` for a detected event.

- **DET_SAVE_GEMAP**
Enable (`true`) or disable (`false`) to save map of the detected event.

- **DET_SAVE_TRAIL**
Enable (`true`) or disable (`false`) to reconstitute trail of a detected event.

- **DET_SAVE_POS**
Enable (`true`) or disable (`false`) to save positions of a detected event.

- **DET_DOWNSAMPLE_ENABLED**
If `DET_METHOD` is `TEMPORAL_MTHD`, this parameter enable to downsample each frame by 2.

- **DET_NB_LE**
If `DET_METHOD` is `TEMPORAL_MTHD`, this parameter sets the maximum number of Local event for each frame.

- **DET_GE_MAX**
If `DET_METHOD` is `TEMPORAL_MTHD`, this parameter sets the maximum number of global event.

- **DET_TIME_BEFORE**
Time in seconds to save before a detected event.

- **DET_TIME_AFTER**
Time in seconds to save after a detected event.

- **DET_TIME_MAX**
Maximum time in seconds for a detected event.

## STACK PARAMETERS

- **STACK_ENABLED**
Enable (`true`) or disable (`false`) to stack frames.

- **STACK_TIME**
Time to stack (in seconds).

- **STACK_INTERVAL**
Time between consecutives stacks(in seconds).

- **STACK_MTHD**
`SUM` or `MEAN` stacked frames.

- **STACK_REDUCTION**
Enable (`true`) or disable (`false`) dynamic reduction to 16 bits.

## STACK PARAMETERS

- **STATION_NAME**
Name of the station with the camera.

## GENERAL PARAMETERS

- **DATA_PATH**
Path where to save data (stacks and events)

- **LOG_PATH**
Path where to save logs.

### STATION INFORMATIONS

### MAIL CONFIGURATION

- **MAIL_DETECTION_ENABLED**
Enable (`true`) or disable (`false`) to send mail notification when a detection occurs.

- **MAIL_SMTP_SERVER**
`SMTP` server for routing mails. For now, password identification on the `SMTP` server is not implemented.

- **MAIL_SMTP_HOSTNAME**
Hostname of the smtp server.

- **MAIL_RECIPIENT**
Mail notification recipient. To defined several recipients, separate their mail adress by ";"