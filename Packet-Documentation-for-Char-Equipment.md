**Packet Documentation.**

**Basics:**
Each major char packet has 4 different parts. Each of these parts is devoted to a separate character.
The order is this: ShastaFantastic, CheekyMonkey, monkeybrown, and then GruntMonkey.

**Backpack:**
_Coming soon..._

**Equipped gear and armor:**
The last 2, sometimes 3 lines of each section are for the char's currently equipped gear. You will see, if you view these lines with a HEX editor, that there are spaces of 8 blank bytes in-between each set of 8 "full" bytes. Each of these sets of bytes is the ID for each piece of gear. The order is this: Helmet, Shoulder/Back(aka armor), Shirt, and then Pants. The way you find the HEX ID for each piece of gear is simple: download this object list if you have not already: [Object List](https://www.dropbox.com/s/ckczcgiz9vp2a8u/objects.xml?dl=0). You then must find the object that you wish to equip. The first text on the line of each new object is the ID. You then convert this number into HEX. However, you are not done yet. You must switch the first set of 4 bytes with the last set of 4 bytes. **Example:** 12 34 becomes 34 12. You then add this number into the packet. 

**For further instructions see here:** [Packet Documentation on CDFalcon's LUNI wiki](http://luni-wiki.wikispaces.com/Packet+Documentation)

Written by CDFalcon.

//NOTE: this is a "Plain English" text, a full, boring documentation is below(posted by pwjones, edited by CDFalcon). This is for the "basic minifigure" with no gear.
