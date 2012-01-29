This page will detail everything needed to setup and use your own edus2 system.  It is fairly involved.  This wiki will start out fairly bare, as questions arise, as well as interest in the system, the answers will be added here.

## Step-by-step instructions to get your system going

### Step 0:  Get the supplies

Order yourself the stuff listed above.

### Step 1: Download and install Ubuntu

This software was originally tested on Ubuntu 11.04

* Go [here](http://www.ubuntu.com/download/ubuntu/download) and download the iso file

* Burn the iso to a DVD, the method to do this varies with operating system

* For full details on installing Ubuntu check out the [Ubuntu installation documentation](https://help.ubuntu.com/community/Installation)

* _NOTE:_ Remember to record your username and password somewhere safe.  For the truly bold, you can configure Ubuntu to boot directly into your user account so you don't have to type in this password every sim.  If you decide to do this you still need the password to change system settings in the future.

### Step 2: Install the prerequisite software

This step requires some knowledge of using linux and the command line, but an attempt has been made to simplify it for the non-hacker

* Open the Terminal application TODO: Insert picture, you may want to update the software sources to make sure any security holes are fixed (you can copy and paste this code into the Terminal if you are viewing this on Ubuntu):

        sudo apt-get update
        sudo apt-get upgrade

* From here you need to run some commands to install the software, first install mplayer, this application will play the video for us:

        sudo apt-get install mplayer

