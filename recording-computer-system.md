# Recording Computer File System and Audio Recording System

In the Gardner Lab, there is a side-room where we house all of our birds for
song recording or recovery immediately after a surgery.

Connected to this room, there is a computer (called Recording-Computer-2.local
on the local network) that runs audio-recording software called boom recorder.
This software is connected to one microphone for each container, and in total,
ther eare 28 containers. Boom recorder saves its recordings into a specific directory
on this computer.

## Notes about Boom Recorder

- Boom recorder saves audio recordings in ~6 minute long chunks. Each file is
  associated with one of the 28 containers that house the birds. You can find the
  channel number corresponding to each bird written on its container.
- Occasionally boom recorder will unexpectedly quit. The solution is to restart
  boom recorder.
- When started, boom recorder will automatically start recording if the `auto`
  checkbox is checked. By default it is a good idea to keep this checked.
- **TURN OFF BOOM RECORDER WHEN SOCIALIZING BIRDS.** It is important to adhere
  to this guideline because noise from other birds will pollute the song
  recordings and render those files basically useless.
- To turn off Boom Recorder, uncheck the `auto` checkbox and hit the `stop`
  button.
- The audio files are named like so:
  `channel_[channel_number].[date]-f[channel_number].wav`

## Using the audio files

It is very important that both audio and image files get cleared from this
coomputer periodically. When the hard disk space is completely filled, no one
else can record the songs they need. That means if you are just recording song
because you are screening birds, _please_ delete the songs after you are done
assesing song viability.

To delete songs, let's say from a bird in box 13, you go to:

- `/Volumes/raid1/recording/13-WAV` and delete all audio files created during the
  screening period (each file has its date in the name so you can use this).
- `/Volumes/raid1/recording/13-IMG` and delete all image files created during the
  screening period

If you are using the audio data for another reason, it is good practice to
transfer the data to the machine you store your experimental data on.

A useful automatic system has previously been developed in the lab, and can be
found [in the laby repositorty](http://github.com/gardner-lab/labpy). Please
read the [README](http://github.com/gardner-lab/labpy/blob/master/README.md) for more
information.

## Folder Structure

### Hard Disks

There are a few hard disks connected to this computer:

- Macintosh HD
  - Not used for audio recording purposes
- `/Volumes/raid1/recording`
  - This disk is where audio files are processed into smaller segments of sound
    that only contain sounds in them
- `/Volumes/disk2/recordingbase`
  - Used to store the files that boom recorder saves. In general, these are
    considered the raw files.

## Audio File Processing System

The audio file processing system is complicated. It relies on files located in
two hard drives, where files from one drive are transferred to the second by one
program, then another program checks the second drive for the newly transferred
files and checks it for sound, and then it sorts any 40 second snippets of sound
from the raw files into directories names based on their channel.

### Transfer files program

The program used for transferring files from the base hard disk to the
'processing' hard disk is found where the raw audio files are saved:

- `/Volumes/disk2/recordingbase/rcopy`
  - To run this script, open a new terminal window and type
    `/Volumes/disk2/recordingbase/rcopy` and hit `enter`

This program checks to make sure there is enough space on the second drive and starts to move the most recent files
from `recordingbase` to `/Volumes/raid1/recording`. Then another program takes over:

### Process files program

The program used for processing files from the `recording` folder is a matlab script called `rloop.m`.
This script can only be run from `MATLAB_R2009` (the oldest running matlab on Recording Computer 2).
If you try to run the script in `MATLAB_R2011`, it will crash. If you try to run matlab from the terminal,
eventually the script will run out of memory and crash. The safest way to run this script is to open
the GUI interface to `MATLAB_R2009`, make sure your workspace is `/Volumes/raid1/recording`, and
run the script (just type `rloop` into the command window).

### Pulling data and chopping song segments

We use common resources for pulling and chopping song segments. The following script requires also the repository `zftftb` and implements a simple file pulling procedure from the recording computer.

[Screening code](https://github.com/gardner-lab/lab-operations/tree/master/utilities/Bird%20screening)

To update the birds to be screened just edit the table in `birds_to_screen.mat` whose columns are the recording box number, the bird's name, and the recording start date. The code will remove all image and sound files created on the recording computer after that date. Screening results are saved in the following table: 

[Available Males](https://docs.google.com/spreadsheets/d/1kTB7YswafIeyzCWfe7T3hbriTi3BTRHEF_IBrlXESyU/edit#gid=1103172191)
