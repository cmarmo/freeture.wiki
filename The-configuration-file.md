The configuration file configuration.cfg is mainly made for the mode 3 of FreeTure (meteor detection mode).

- **CAMERA_TYPE**
There are for now 4 available values for this parameter:
  * `BASLER` to grab frames from a Basler camera.
  * `DMK` to grab frames from a DMK camera.
  * `FRAMES` to provide frames to freeture by reading a set of recorded fits frames from a directory.
  * `VIDEO` to provide frames to freeture by reading a prerecorded video.

- **CAMERA_NAME**
If the `CAMERA_TYPE` is a GigE camera, then the camera's name has to be write here. The name can be recovered by running freeture in mode 1.

- **CAMERA_ID**
If there are several available GigE camera and `CAMERA_NAME` is not setted then the `CAMERA_ID` can be used to select the wanted device.
The device ID can be known by running freeture in mode 1.

- **VIDEO_PATH**
If `CAMERA-TYPE` is `VIDEO`, the path of the video has to be defined here.

- **FRAMES_PATH**
If `CAMERA-TYPE` is `FRAMES`, the path of the fits frames has to be defined here.

- **FRAMES_SEPARATOR**
Each event's fits frames has to be numbered. The number have to be isolated by separators like "_".
For example : frame_ 09.fit

- **FRAMES_SEPARATOR_POSITION**
This parameter get the position of the number in the fits filename.
In the example : `frame_ 09.fit`
The position is 1 because "_" splits the filename in two string. The first string is indexed by the number 0 and the other by the number 1

- **ACQ_FPS**
Acquisition frequency if `CAMERA_TYPE` is a GigE camera.

- **ACQ_BIT_DEPTH**
Acquisition format if `CAMERA_TYPE` is a GigE camera. Possible values are `MONO_8` or `MONO_12`

- **ACQ_EXPOSURE**
Exposure time if `CAMERA_TYPE` is a GigE camera.

- **ACQ_GAIN**
Gain if `CAMERA_TYPE` is a GigE camera.

- **ACQ_MASK_PATH**
Path of the mask to apply on each frame for the detection process.

- **ACQ_BUFFER_SIZE**
Size of the buffer which keep `n` last frames in memory. Size in seconds.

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

- **DEBUG_ENABLED**
Enable (`true`) or disable (`false`) debug.

- **DEBUG_PATH**
Path of debugging data.

- **STATION_NAME**
Name of the station with the camera.

- **CFG_FILECOPY_ENABLED**
Enable (`true`) or disable (`false`) to copy the configuration file for each day directory.

- **DATA_PATH**
Path where to save data (stacks and events)

- **LOG_PATH**
Path where to save logs.

- **MAIL_DETECTION_ENABLED**
Enable (`true`) or disable (`false`) to send mail notification when a detection occurs.

- **MAIL_SMTP_SERVER**
`SMTP` server for routing mails. For now, password identification on the `SMTP` server is not implemented.

- **MAIL_SMTP_HOSTNAME**
Hostname of the smtp server.

- **MAIL_RECIPIENT**
Mail notification recipient. To defined several recipients, separate their mail adress by ";"