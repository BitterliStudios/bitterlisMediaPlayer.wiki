# Overview
This is a side project I started back around December of 2018 after seeing a tutorial page about playing sampled audio files in java. At the start of this school year, I decided that I would give myself the challenge of turning it into a graphically driven program with sliders and controls. Later, I decided to push myself further to see if audio effects like reverb and equalization can be added. Ultimately, it turned into a multimedia player.

***
## How to use
Included in the repository is the specific libraries used. As of version B_0.9.1, VLCJ 3.12.1 is the only external jar. After creating a new workspace in Eclipse, this will be recognized as a project folder. After configuring the external jar, run the "start.java" file. This will launch the program. Select a file using the file chooser and hit okay. The program will then make the player window and start playing the file.

## Features
There are options to control video and audio effects, including video picture adjustments and the equalizer. Saving and loading presets is also functional, creating a text file in the project folder. Inside the github repository, there is already a presets file containing two presets.
The controls at the bottom control the playback of the file; including play, pause, looping, seeking, and volume. The slider shows the playback position and clicking any part of the slider jumps the file to that position.
Using any of the key controls in the list below also control the media playback.


***
## Key controls
Options to change these key binds may be added depending on time.
* **F** - Toggle fullscreen.
* **ESC** - Exit fullscreen.
* **SPACE** - Play/Pause playback.
* **PLUS** - Increase playback speed by 10%.
* **MINUS** - Decrease playback speed by 10%.
* **EQUALS** - Increase playback speed by 10%.
* **N** - Go to next track in playlist.
* **P** - Go to previous track in playlist.
* **S** - Stop media playback.
* **UP** - Increase the volume by 10%.
* **DOWN** - Decrease the volume by 10%.
* **RIGHT** - Dub 5% ahead in the media.
* **LEFT** - Dub 5% behind in the media.
* **M** - Mute media playback.
* **E** - Go to the next frame (videos only).
* **L** - Toggle looping.

***
## Plans for the future
The plan is to have this as a stand alone jar file.