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