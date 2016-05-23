### Logging videos using Blackmagic Micro Studio 4K
The video logger is set up on the secondary control station (Gondolin). This machine is in the same community as Vis04 and they are physically connected via a secondary NIC. This allows the video logs to be in sync with the robot but use a separate NIC to store the data directly onto the NAS via the network.

The NAS is locally mounted at ```/media/bignas```.

![](http://terminator.robots.inf.ed.ac.uk/public/valkyrie/guides/BlackmagicMicroStudio4Kconnection.jpg)

**Before you start recording videos:**
 1. Plug the camera into power (see picture above). They camera can stay plugged in all the time.
 1. Connect the camera to a display screen using an HDMI cable. The screen has to be able display 1080p video format (Currently only the large TV on the stand can do this).
 1. Turn on the camera.
 1. Adjust the focus and zoom using the controls on the lens (see the picture above). Use the HDMI monitor to display the focused areas. Sharp edges will be highlighted with green. High brightness areas will have animated zebra overlay over them. See the picure below.
 1. (optional) You may disconnect the monitor screen now. The setting will be preserved until the camera is switched off.


![](http://terminator.robots.inf.ed.ac.uk/public/valkyrie/guides/BlackmagicMicroStudio4Kmonitor.jpg)

**Recording video logs:**
 1. Start the bot-procman-sheriff with the following config file ```$DRC_BASE/software/config/video_capture/video_capture_edi.pmd```.
 1. 

### Recording the Visualization Window

Director has built in video capture tools (on the right side is a movie camera icon):
- 'Lock View Size' to 1280x720
- hit 'Record Video Frames'
- then convert the still images to a movie AND COMPRESSES IT!

10-15mb / min should be possible.

That's pretty good but I sometimes use handbrake to conver that movie (an mp4) to an m4v using handbrake:
http://askubuntu.com/questions/107915/how-do-i-download-and-install-handbrake
Which makes it smaller again. (Certainly use handbrake if doing a screen capture with record-my-desktop)

### Screen Recording

Sometimes it is desirable to record the whole screen, not just the visualization window.  You can use a tool called [gtk-recordmydesktop](https://wiki.ubuntu.com/ScreenCasts/RecordMyDesktop) to do this.  For very long videos, sometimes the recordmydesktop tool can by unwieldy.  I have had very good luck using this script for raw capture to an mkv file, which can be compressed later with handbrake:

    #!/bin/bash

    width=2560
    height=1600
    offset_x=0
    offset_y=0
    framerate=30

    timestamp=`date +%Y-%m-%d__%H-%M-%S`
    output_file=$HOME/screen_capture_${timestamp}.mkv


    avconv -f x11grab -r $framerate -s ${width}x${height} -i :0.0+${offset_x},${offset_y} \
           -vcodec libx264 -pre lossless_ultrafast -threads 0 $output_file

Note, the avconv tool is a fork of ffmpeg.  On other systems and guides you will see ffmpeg instead of avconv.
For more information about video encoding, see the [ffmpeg wiki.](https://trac.ffmpeg.org/wiki/Encode/H.264).