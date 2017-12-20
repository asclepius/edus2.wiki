The intention of our build was to incorporate a reader that would work with the standard supplied Laerdal tags and the SonoSim tags on the 13.56Mhz RFID Range. 

The second desire was to be able to make this function off a Raspberry Pi 3 allowing the unit to be built for less and to also create an image file that could be distributed and quickly installed on a Raspberry PI 3 

The difficulties have been taking advantage of the Pi's video hardware acceleration and finding a suitable RFID module to receive the 13.56MHz tags used by Laerdal. 

The current builds status is a working version of Paul's software that's been modified to take serial input as opposed to HID input thats picking up the Laerdal/SonoSim tags placed in the provided pockets of the Torso skin. The video playback on the PI is played full-screen when activated.

The Pi 3 case is a vesa compatible 3D printed mounting that attaches to the back of the monitor being used. 

To Do List:

- Rework the RFID reader into the probe in a different way - Hot glue reduces the reception considerably
- Incorporate HID/Serial readers to be switched between if desired.
- Add a serial configuration setting to the setup dialog.
- Add Serial/HID selection in setup dialog.
- Set the RFID reader to read continuously and poll to quit the video if serial buffer is empty for a certain amount of 
  time.
- Upload all code to Github
- Create a stable working Image to upload to Github


The white housing contains the Pi which is normally fastened into the back of the display.




