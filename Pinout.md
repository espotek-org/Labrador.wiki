![The Labrador board with the short name and the function of every pin](images/pinout-full.png)

Every pin has a short name of its own, and the app uses the same names. **Help → Pinout Diagram** shows this diagram in the app. The [pinout reference](https://github.com/espotek-org/Labrador/blob/unified-app/Documentation/pinout.md) describes each pin and its electrical limits.


## AC-coupled pins

The AC coupled pins (`OSC1-AC`, `OSC2-AC`, `SG1-AC` and `SG2-AC`) remove the DC component from your signals, and are meant mainly for audio purposes and dual-ended opamps. **For general use, you will almost always want to use the DC-coupled pins**, as they do not alter your signal in any way.


## Duplicate oscilloscope pins 

The duplicate oscilloscope pins (`OSC1-DC2`, `OSC1-DC3`, `OSC2-DC2` and `OSC2-DC3`) are there for measuring resistance and capacitance on the multimeter.  You do not need them otherwise.


## Fuse bypass pins

The fuse bypass pins (to the immediate left of the USB connector on the diagram) are used for bypassing the fuse, if you need to, by shorting them together. The top pin, `FUSE1`, is a 5V pin directly from the USB connector, and the bottom pin, `FUSE2`, is the 5V output of the fuse.

The fuse is a PTC resettable fuse, with a maximum current of around 400 mA.