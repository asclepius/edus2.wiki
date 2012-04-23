## Required hardware

* Laptop or computer running any OS compatible with X11 and MPlayer
* An [Olimex 125 kHz RFID reader](http://www.sparkfun.com/products/8856)
* Compatible 125 kHz RFID tags such as these [wallet-card style](http://search.digikey.com/us/en/products/28141/28141-ND/1774533) ones, or these [disc-shaped](http://search.digikey.com/us/en/products/32397/32397-ND/2666924) ones
   * There are 27 scans currently in the default install.  As such ordering at least 30 tags would be a good plan.  If your sim mannequin allows you to use the wallet sized ones under the skin, this is excellent.  If you cannot hide these under the skin, for some or all of your tags, you can use the smaller disc-shaped ones and tape them to the mannequin when you need them.  
* You will also need a [USB extension cable](http://www.sparkfun.com/products/517)

## Probe Design

_Important design considerations_
* The RFID reader works best with the antenna (coil of wire) side facing the RFID card flat on.  Side-on or end-on will likely not work.
* The original prototype installed in a real probe casing was created by removing the black heat shrink and desoldering the USB connector so the reader was short enough to fit in the case. The connector was resoldered with a few inches of wire so it would fit inconspicuously inside the probe casing.


You will likely want to create a more realistic probe for the sim lab.  A few ideas include:

* Cutting one out of wood and fixing the RFID reader to this
* Resin casting a real probe and embedding the reader inside this.  This would make an excellent probe but is more involved.  If this [little kid](http://blog.makezine.com/2011/01/12/simple-molding-and-casting-for-toy/) can make a resin cast of her toys you can make one of your probe.  _We are not responsible for any probes destroyed in this process!_


### A first run at an affordable mock-up

![Mock-up probe faked from Pneumostat](http://farm8.staticflickr.com/7187/6957798154_61002fbed8.jpg)

This is a modified [Pneumostat chest tube drain/valve](http://www.atriummed.com/en/chest_drainage/pneumostat.asp).

It looks like a probe if the white connector is cut off (actually I cut it off then drilled out the remainder because it extends inside and prevents the RF reader getting right to the base (the 'top' on the picture on that website).

Hack saw cut between the white and clear plastic - just to get inside (I couldn't break the glued join).

Drilled out a hole in the clear plastic (actually, two, joined together to make a hole big enough for the USB cable end to pass in).  Then cut (I used a  small square file) from that hole to the clear plastic extended bit (the bottom on the photo on the site), so that the USB cable can be slid into that channel, which looks like it was meant to have the cable coming out of it.

......super good, I was very happy....but.....the RF reader doesn't fit in the nose of the thing flat, just end on......and it only picks up when passed over the RFID cards flat.   So, to pick up the RFID card it has to be held in an almost flat position.  Of course, once it has picked it up, the position can change because it just needs to recognise it once for EDUS2 to start the video running.

Even reading the above, I don't think the current RFID reader with the modifications described (removal of the USB connector and re-soldering with a wire between) would fit to allow the probe to be held upright to pick up the RFID.  I am wondering if the copper coil (the antenna) on the RFID reader can be de-soldered and repositioned.....I would need a spare one to try this and currently I do not have one.

......looking for a smaller RFID reader, or one with the coil in a different orientation...
