This page will detail everything needed to setup and use your own edus2 system.  It is fairly involved.  This wiki will start out fairly bare, as questions arise, as well as interest in the system, the answers will be added here.

## Step-by-step instructions to get your system going

### Step 0:  Get the supplies

Order yourself the stuff listed on the [[Hardware]] page.

### Step 1: Download and install Ubuntu

This software was originally tested on Ubuntu 11.04 
[NB: see added notes for installing on (the older) Ubuntu 10.04 LTS (Lucid Lynx)]

* Go [here](http://www.ubuntu.com/download/ubuntu/download) and download the iso file

* Burn the iso to a DVD, the method to do this varies with operating system

* For full details on installing Ubuntu check out the [Ubuntu installation documentation](https://help.ubuntu.com/community/Installation)

* _NOTE:_ Remember to record your username and password somewhere safe.  For the truly bold, you can configure Ubuntu to boot directly into your user account so you don't have to type in this password every sim.  If you decide to do this you still need the password to change system settings in the future.

### Step 2: Install the prerequisite Ubuntu software

This step requires some knowledge of using linux and the command line, but an attempt has been made to simplify it for the non-hacker

* Open the Terminal application TODO: Insert picture, you may want to update the software sources to make sure any security holes are fixed (you can copy and paste this code into the Terminal if you are viewing this on Ubuntu):

        sudo apt-get update
        sudo apt-get upgrade

* From here you need to run some commands to install the software that the edus2 application needs installed to work.  Mplayer will play the video for us; git is used to download the code from github:

        sudo apt-get install mplayer
        sudo apt-get install git

* Test mplayer, the following command should result in a movie player starting:

        mplayer

[NB: In Ubuntu 10.04 LTS mplayer may not start and you may see a 'relocation' error in the terminal screen.  This is a bug but it is easily worked around by installing a newer version of mplayer.  Go here https://launchpad.net/~rvm/+archive/mplayer and follow the instructions for adding the ppa (Click 'Read about installing') and then install mplayer.  Test again that mplayer works.]

### Step 3:  Clone and install the software from github

* Clone the repositories needed from github.  This includes the py-mplayer bindings that edus2 uses to control mplayer from within the application as well as the edus2 code itself:

        cd ~
        mkdir src
        cd src
        git clone https://github.com/baudm/mplayer.py.git
        git clone https://github.com/asclepius/edus2.git

* mplayer.py needs to be installed from the code we just downloaded.  Enter the directory and run the setup script:

        cd ~/src/mplayer.py/
        sudo python setup.py install

* Finally, we can download the videos from github (see the [[Scans]] page for accessing the videos individually:
        
        cd ~/src/
        git clone https://github.com/asclepius/edus2_video.git

[Ubuntu 10.04 additional note. The EDUS2 program requests that Gtk+ 2.4 is installed.  Ubuntu 10.04 has Gtk+ 2.20 and thus the program will not run.  This is easily fixed by editing line 3 in ~/src/edus2/EDUS2.glade to say requires lib="gtk+" version="2.20" rather than lib="gtk+" version="2.24"

        cd ~/src/edus2
        gedit EDUS2.glade

then change the version for gtk+ on the 3rd line.   Save and exit.]


### Step 4: Configure the program

Now we need to setup the RFID cards you purchased so that the edus2 software recognizes them and brings up the scans desired.  

* First label the cards for each scan you want, the names of all the scans are listed on the [edus2_video](https://github.com/asclepius/edus2_video) page.  You might as well label all 27 wallet sized cards.

* Fire up the software:

        cd ~/src/edus2
        ./EDUS2_wrapper.sh

* For each card you must do the following (a simplification to this process is on going):
    * Click "Settings"
    * Click "Add"
    * Type the scan name in
    * Scan the card with your USB connected probe
    * Select the file associated with that name
    * Click "Apply"

