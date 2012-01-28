This page will detail everything needed to setup and use your own edus2 system.  It is fairly involved.  This wiki will start out fairly bare, as questions arise, as well as interest in the system, the answers will be added here.

## Required hardware

* Laptop or computer running any OS compatible with X11 and MPlayer
* An [Olimex 125 kHz RFID reader](http://www.sparkfun.com/products/8856)
* Compatible 125 kHz RFID tags such as these [wallet-card style](http://search.digikey.com/us/en/products/28141/28141-ND/1774533) ones, or these [disc-shaped](http://search.digikey.com/us/en/products/32397/32397-ND/2666924) ones
* You will also need a [USB extension cable](http://www.sparkfun.com/products/517)

## Required software
* Python-Mplayer module
* MPlayer with support compiled for X11
* X11

The system has been tested on Mac OS X 10.6-7, and Ubuntu Linux 11.04.  The Mac OS X prototype made heavy use of [Macports](http://www.macports.org) for installing the necessary software.

mplayer-devel was used with the mencoder_extras and x11 options:
    sudo port install mplayer +mencoder_extras +x11

## Acquiring the EDUS2 software

The source code is available on github.[https://github.com/asclepius/edus2](https://github.com/asclepius/edus2)

A bootable DVD is in the works based on Ubuntu linux that will simply require the user to boot the DVD and connect a scanner.

## Step-by-step installation instructions

Follow the steps here to get your system going.

### Step 0:  Get the supplies

Order yourself the stuff listed above.

### Step 1: Download and install Ubuntu

This software was originally tested on Ubuntu 11.04

* Go [here](http://www.ubuntu.com/download/ubuntu/download) and download the iso file

* Burn the iso to a DVD, the method to do this varies with operating system

* For full details on installing Ubuntu check out the [Ubuntu installation documentation](https://help.ubuntu.com/community/Installation)

* _NOTE:_ Remember to record your username and password somewhere safe.  For the truly bold, you can configure Ubuntu to boot directly into your user account so you don't have to type in this password every sim.  If you decide to do this you still need the password to change system settings in the future.