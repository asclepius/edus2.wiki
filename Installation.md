This page will detail everything needed to setup and use your own edus2 system.  It is fairly involved.  This wiki will start out fairly bare, as questions arise, as well as interest in the system, the answers will be added here.

## Required hardware

* Laptop or computer running any OS compatible with X11 and MPlayer
* An Olimex MOD-RFID125 RFID reader
* Compatible 125 kHz RFID tags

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

