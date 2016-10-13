## Required hardware

* Laptop or computer running any OS compatible with X11 and MPlayer
* An [Olimex 125 kHz RFID reader](https://www.olimex.com/Products/Modules/RFID/MOD-RFID125/) (I have never purchased directly from Olimex but others in North American have been happy with service!)
   * Alternate devices should work as long as the operating system recognizes them as a keyboard/human interface device they output a string followed by a newline
* ~~Compatible 125 kHz RFID tags such as these [wallet-card style](http://search.digikey.com/us/en/products/28141/28141-ND/1774533) ones, or these [disc-shaped](http://search.digikey.com/us/en/products/32397/32397-ND/2666924) ones~~
   * **UPDATE:** Digikey has been able to determine for us that the above tags will often **not work correctly** with the RFID reader listed above, due to the various encoding methods used with these RFID tags. We're in the process of finding a suitable RFID reader and RFID tag replacement combination. In the meantime, we **DO NOT** recommend purchasing the above listed RFID tags.
   * There are 27 scans currently in the default install.  As such ordering at least 30 tags would be a good plan.  If your sim mannequin allows you to use the wallet sized ones under the skin, this is excellent.  If you cannot hide these under the skin, for some or all of your tags, you can use the smaller disc-shaped ones and tape them to the mannequin when you need them.  
* You will also need a [USB extension cable](http://www.sparkfun.com/products/517)

## Probe Design

_Important design considerations_
* The RFID reader works best with the antenna (coil of wire) side facing the RFID card flat on.  Side-on or end-on will likely not work.
* The original prototype installed in a real probe casing was created by removing the black heat shrink and desoldering the USB connector so the reader was short enough to fit in the case. The connector was resoldered with a few inches of wire so it would fit inconspicuously inside the probe casing.


You will likely want to create a more realistic probe for the sim lab.  A few ideas include:

* Cutting one out of wood and fixing the RFID reader to this
* Resin casting a real probe and embedding the reader inside this.  This would make an excellent probe but is more involved.  If this [little kid](http://blog.makezine.com/2011/01/12/simple-molding-and-casting-for-toy/) can make a resin cast of her toys you can make one of your probe.  _We are not responsible for any probes destroyed in this process!_
* Emptying out a deodorant stick, cutting out a hole in the "twist end" of the deodorant stick, and then gluing the RFID reader inside the head of the deodorant stick. We found that this method provides a fairly realistic looking probe.


#List of probes:

* [[Original Probe]]
* [[BC Probe]]
* [[Brisbane Probe]]

#Other ideas

* Olszynski's [[edus2-costume mashup]]!