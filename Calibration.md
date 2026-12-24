Every Labrador board is slightly different, so its oscilloscope and power supply can read a little off until they are calibrated. Calibration takes a few minutes and needs only jumper wires.

The steps below are for the current app. They follow Lief Koepsel's guide, [Installation and Calibration](https://www.wellys.com/posts/lab_installation_calibration/), which also has a video. The photos on this page are from that guide, used with the author's permission. The guide was written for the older app, so its screens look different.

# What to expect from a calibrated board

**An oscilloscope input with nothing connected reads about 1.65 V, not 0 V.** This is normal, and it stays that way after calibration. Labrador measures positive and negative voltages by holding each input at a bias of about 1.65 V, and an open input shows that bias.

| What is connected | Uncalibrated board | Calibrated board |
| --- | --- | --- |
| Nothing (oscilloscope) | Somewhere near 1.6 V, and CH1 and CH2 can differ | About 1.65 V on both channels |
| The input is connected to ground | Near 0 V, but can be slightly off | Close to 0 V |

So to check a calibration, connect the input to ground and look for 0 V. An open input can't tell you whether the calibration is right.

**The multimeter is different.** It measures the difference between its two inputs. With nothing connected both sit at about the same bias, so it reads around 0 V.

**Most bench oscilloscopes read about 0 V with nothing connected**, because their inputs are tied to ground through a large resistor (usually 1 MΩ). An open input on any oscilloscope can also pick up mains hum and other noise.

# Before you start

* Connect the board and wait for the app to report it as connected.
* Open the calibration window: **Device → Calibration...** In the compact touch layout, use **MENU → Calibrate**.
* The window shows whether the oscilloscope and the power supply are calibrated, and with what values.

# 1. Calibrate the oscilloscope

It is easier to ground both channels at once if you prepare the wires first:

1. Run a jumper wire from each oscilloscope channel (CH1 and CH2) to the same empty row of a breadboard.
2. Add one more jumper wire to that row, and leave its other end free. This is the wire that will touch the USB shield.

Use the DC pin of each channel. On both headers it is the pin nearest to the long header at the edge of the board:

![A Labrador plugged into a breadboard, with labels on two pins: pin 1 of the outermost connector is oscilloscope channel 1 DC, and pin 1 of the inner connector is oscilloscope channel 2 DC](images/calibration-scope-pins.jpg)

*Photo: Lief Koepsel. The two wires here end in the same breadboard row, as in step 1.*

Then, in the calibration window:

1. Press **Calibrate Oscilloscope**.
2. **Step 1 of 2:** disconnect everything from CH1 and CH2 at the board, then press **Next**. The app measures the bias of each channel, which should be about 1.6 V.
3. **Step 2 of 2:** plug the CH1 and CH2 wires back in, and hold the free jumper wire against the metal outer shield of the USB connector. Wait until both signals have dropped to about 0 V, then press **Next** and keep the wire still until the measurement ends.

![A hand holding the free jumper wire against the metal shield of the USB connector, with the two oscilloscope wires joined to it on the breadboard](images/calibration-usb-shield.jpg)

*Photo: Lief Koepsel*

If the app says the values are out of range, check the wires and start again. Your previous calibration is kept until a new one succeeds.

# 2. Calibrate the power supply

1. Connect the oscilloscope's CH1 (DC) pin to the positive output of the power supply. **Disconnect everything else from the power supply first**, because the app sets it to 5 V and then to 10 V.
2. Press **Calibrate PSU**, then **Next**, and leave the wires alone until it finishes.

If the board is plugged into a breadboard, check which way round it is. The red **+** power pin has to go into the breadboard's positive rail, so use the end of the breadboard where the positive rail is on the inside.

![One jumper wire from oscilloscope channel 1 to the power supply. Its other end can go to the positive power supply pin on the board, or to the breadboard's red rail on the inside](images/calibration-psu-wiring.jpg)

*Photo: Lief Koepsel*

# 3. Check the result

First ground CH1 and CH2 again. Both should read close to 0 V.

Then use the signal generators to test the oscilloscope:

1. Connect Signal Generator 1 to CH1 and Signal Generator 2 to CH2.
2. On the **Signals** page, turn both generators on and choose a waveform for each. The picture below uses a 2 V peak-to-peak sine at 891 Hz and a 1.5 V peak-to-peak square at 557 Hz.
3. Both signals should appear on the plot, at about the voltages you set.

![The app with both signal generators connected to the oscilloscope: a sine on CH1 and a square on CH2](images/calibration-loopback-test.png)

If both channels show the same signal and one trace hides the other, give one of them an **Offset** on the **Scope** page to move it away.

# Where the calibration is stored

The app saves the calibration on your computer, and also on the board itself. When you connect a board that has a calibration stored on it, the app uses that one, so the calibration goes with the board to another computer.
