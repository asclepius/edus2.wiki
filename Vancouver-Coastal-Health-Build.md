[VCH Coastal Simulation Program](http://www.vch.ca/for-health-professionals/education/coastal-simulation-program)

For any information, suggestions, or advice regarding this build please feel free to email: mark.searra@vch.ca or Christina.choung@vch.ca

For this build Ive been getting a lot of assistance and advice from The Edus2 Team, Jeff at Victoria and Chris from Interior Health who both have already built and implemented their own versions. 

**There were a number of modifications I wanted to implement on the build:**

* Find the Laerdal/SonoSim RFID Protocol to make the probe compatible with standard tags received with the SimMan3G 
* Get Edus2 running on a Raspberry Pi 3 
* 3D Print a case to mount the Pi on the back of a display
* Find a way to automatically stop the video when the probe is removed from a Tag

**Challenges so far:**

* Working out the Laerdal Tag protocol through trial and error and finding a receiver that supports the protocol <b>(ISO 15693 Icode Sli)</b> and learning to interface to the receiver to adjust receiver settings. 
* The compatible receiver uses serial or i2c for communication so the software needed to be adjusted to accept serial input instead of keyboard input
* Created a mock 3D Printed probe which worked great but wasn't realistic
* Fitting the rigid antenna into a proper ultrasound probe

**Hardware Required**

1. Display with Vesa Mount holes these come in 2 sizes 100mmx100mm hole distance for large displays and 75mmx75mm hole distance for smaller displays. The Pi 3 case mounts using either M6 or M8 depending on the display. HDMI Input preferable or use an HDMI to VGA Converter _(These sometimes require external power) _  

2. Raspberry Pi3 with SD Card. 

3. Rfid Module + USB to serial converter (generic/ftdi).

4. 3D Printer for the PI case. 

5. Old damaged Ultrasound Probe and a new ultrasound shell.

First step was finding suitable hardware for the purposes listed above, the cheapest and most flexible in terms of configuration is a receiver built by [Jinmuyu](http://www.jinmuyu.com/hf-rfid-modules/jmy5011.html) JMY511 and 3cmx3cm antenna.

Second step was configuring the receiver to use serial communication and working out how to communicate with the device to change all the settings.

**Build Process**

Solder the the antenna onto the RFID probe and get the FTDI Serial-USB chip working. The black and red wires carry 5v from the USB FTDI Chip, the red is shorted for the selection of serial communication as opposed to i2c. Blue and green are your TX/RX serial communication wires. 

<img src="https://farm5.staticflickr.com/4686/25489307948_d18e0927e9.jpg" width="200" height="325" alt="RFID Module">
<img src="https://farm5.staticflickr.com/4685/39328793912_cc65510be2.jpg" width="200" height="325" alt="Edus2">
<img src="https://farm5.staticflickr.com/4642/24494109917_5d79952380.jpg" width="200" height="325" alt="Edus2">

To use an original probe cable cover the mini-USB needs to be cut and threaded through the housing and then soldered as below.

<img src="https://farm5.staticflickr.com/4587/38481020095_dc7b298831.jpg" width="200" height="325" alt="Edus2">
<img src="https://farm5.staticflickr.com/4647/25489307918_f04818917e.jpg" width="200" height="325" alt="Edus2">
<img src="https://farm5.staticflickr.com/4726/38650679124_40d11feece.jpg" width="200" height="325" alt="Edus2">

Fit all the electronics into a probe. I did find that glue on the antenna hinders the reception so had to remove the majority of it from the antenna. I ended up soldering another chip with thicker gauge wire which resolved the reception problems that were intermittent.

<img src="https://farm5.staticflickr.com/4729/39358083861_2df15efb79.jpg" width="200" height="325" alt="Edus2">
<img src="https://farm1.staticflickr.com/884/39563942100_a9ac84c78b.jpg" width="200" height="325" alt="Rewire">
<img src="https://farm5.staticflickr.com/4689/38650696934_5f612109c5.jpg" width="200" height="325"  alt="Untitled">

Pi Case 3D Printed from [Thingiverse](https://www.thingiverse.com/download:2005320)

<img src="https://farm1.staticflickr.com/815/26502089597_ef4266fc59.jpg" width="325" height="200" alt="Pi in case">
<img src="https://farm1.staticflickr.com/888/40660037784_950cb0e08e.jpg" width="325" height="200" alt="Pi on monitor">


Inserted Laerdal Tags into the new 3G RFID compatible skin, had to make a very small incision to slide the tags in place. Make sure you use an oral TAG next to the arm or it will create interference when running the manikin. Alternatively disable SimMan3G RFID altogether. 

<img src="https://farm5.staticflickr.com/4683/39328978372_0bfa16a49a.jpg" width="200" height="325" alt="Laerdal Rfid Tags">
<img src="https://farm5.staticflickr.com/4681/38481018705_5217395351.jpg" width="200" height="325" alt="Edus2">

Modified the code and mode of the RFID receiver to kill the video when the probe stops receiving a signal from the Tag. Little bit buggy but seems to work well enough for effective use in Simulation. 

Have a look at the video below!!! To view the video click on the image. 

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/33065627@N04/24494110347/in/dateposted-public/" title="Edus2"><img src="https://farm5.staticflickr.com/4691/24494110347_d474596169_z.jpg" width="360" height="640" alt="Edus2"></a>

All the updated code is available here: https://github.com/msearra/edus2

