### The software interface is greyed out and says "Device Not Detected" (Windows)

First, try the steps outlined here:

[https://www.youtube.com/watch?v=t2F1rFmyQmY](https://www.youtube.com/watch?v=t2F1rFmyQmY)

If that doesn’t solve the problem, open the Device Manager.  You should be greeted with a screen like this:

![image_6](https://user-images.githubusercontent.com/22040436/35839097-a524de48-0b42-11e8-9ebc-9215abbb338d.png)

Look for *Labrador*.  

**If it’s under the heading of "libusbK USB Devices"** but has a little yellow triangle on it, then the driver is correctly installed and configured - however there is not enough bandwidth.  

Move Labrador to a different USB port that does not share bandwidth with devices that stream constantly (in proper terminology: isochronous/interrupt devices).  This includes things like keyboards, mice and speakers.

Some suggestions:

* If you’re using a hub, connect your other devices to the hub and give Labrador its own dedicated port.

* Plug your other devices into your USB2.0 ports, and Labrador into the USB3.0 or eSata ports (or vice versa).

* Devices that stream constantly (webcams being the most common culprit) are the most likely to compete with Labrador for bandwidth.  If you are forced to share a port with Labrador, share it with something like a USB flash drive or card reader that does not stream constantly.

* If need be, disconnect unneeded USB devices.

Your Labrador board should start working.

**If it’s under the heading of "Other Devices"**, then the driver is not correctly installed and configured.  To configure manually:

* Double click on the device name to open the Properties window.

* Select "Update Driver", from the Driver tab.
![image_7](https://user-images.githubusercontent.com/22040436/35839098-a7ba94d6-0b42-11e8-9db4-3aee21e49db4.png)

* Select "Browse my Computer for Driver Software" (Locate and install driver software manually).

* Select "Let me pick from a list of devices on my computer". 

* Then select "libusbK Usb Devices" from the list and the device will connect.
![image_8](https://user-images.githubusercontent.com/22040436/35839103-ad27b25a-0b42-11e8-99f7-7da9c5e34f12.png)

* Note: if you cannot see "libusbK Usb Devices", do not try to be smart and select libusb-win32, libusb0 or anything similar.  Instead, re-run the installer and make sure that both driver boxes are ticked and installation completes successfully.

**If the device is not found at all.**

* Ensure you’re using a cable that has data lines.  Some micro-USB phone charging cables are power-only!

* Remove all wires from your Labrador board. And unplug and re-plug it in, twice if necessary.  This will get it out of bootloader mode.

### USB connection issues (other platforms)

On non-Windows platforms, the Labrador reserves the entire bandwidth of a USB hub in order to ensure it gets a solid connection.  Move Labrador to a different USB port that does not share bandwidth with devices that stream constantly (in proper terminology: isochronous/interrupt devices).  This includes things like keyboards, mice and speakers.

Some suggestions:

* If you’re using a hub, connect your other devices to a hub supporting High Speed (480MB/s or higher speeds) and give Labrador its own dedicated port.

* Plug your other devices into your USB2.0 ports, and Labrador into the USB3.0 or eSata ports (or vice versa).

* Devices that stream constantly are the most likely to compete with Labrador for bandwidth.  If you are forced to share a port with Labrador, share it with something like a USB flash drive or card reader that does not stream constantly.

* If need be, disconnect unneeded USB devices.

Your Labrador board should start working.

Some Mac OSX users have reported driver-related issues that prevent the Software Interface from communicating with the Labrador board.  To fix it, install [homebrew](https://brew.sh/) and then run the following two commands from the terminal:

``brew update``
``brew install libusb``

After resetting your computer, it should work.

On Mac OSX or Linux, it may also be necessary to download ``dfu-programmer``.  Instructions for doing so are given in the [Manual firmware recovery](#manual-firmware-recovery) section.

### All other problems.

If you’re having any other issues with your board, we are happy to help.

The best thing to do is to [search first for a known issue on the project's GitHub repository](https://github.com/EspoTek-org/Labrador/issues).
If none can be found, open a new discussion topic in GitHub repository. That way any solutions will be posted publicly, any community member can provide assistance and in case a new issue is found, the discussion can be converted into a known issue by maintainers.

### Manual firmware recovery

In the case where the automatic firmware recovery tool fails, you can wipe and re-flash the board manually.

To do this, you'll need to use the `dfu-programmer` tool via the command line.  
(If you've never used the command line before, don't worry!  Every single step will be described here)  
**Manual firmware recovery will only work when the board is in [Bootloader mode](https://github.com/EspoTek/Labrador/wiki#firmware-and-bootloader-mode).  It WILL NOT work in regular mode**

#### Windows

DFU Programmer comes installed with the Windows version of EspoTek Labrador by default.  
Before you run it, all you need to do is open up the Command Prompt and type in:  
`cd "C:\Program Files\EspoTek\Labrador\firmware"`  
Then, run the following two commands to re-flash your device:  
`dfu-programmer atxmega32a4u erase --force`  
`dfu-programmer atxmega32a4u flash labrafirm_0007_01.hex`

#### macOS

On macOS, you'll first need to install the Homebrew package manager.  
To do this, open a terminal and enter:  
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`  
Then, you can install `dfu-programmer` from homebrew with the command:  
`brew install dfu-programmer`  

The firmware file can be downloaded from this page here:  
https://github.com/EspoTek/Labrador/tree/master/Desktop_Interface/resources/firmware  
Download the latest version ending in `_02.hex` (at the time of writing, `labrafirm_0007_02.hex`)

Then run the following two commands:  
`dfu-programmer atxmega32a4u erase --force`  
`dfu-programmer atxmega32a4u flash /path/to/labrafirm_xxxx_xx.hex`  
(You'll need to replace the `/path/to/labrafirm_xxxx_xx.hex` bit with the actual path to your firmware file.  You can get this by simply dragging the file onto the terminal window.

#### Linux
Most common Linux distributions should provide a `dfu-programmer` package.  For example, on Ubuntu:  
`sudo apt install dfu-programmer`  

The firmware file can be downloaded from this page here:  
https://github.com/EspoTek/Labrador/tree/master/Desktop_Interface/resources/firmware  
Download the latest version ending in `_02.hex` (at the time of writing, `labrafirm_0007_02.hex`)

Then run the following two commands:  
`dfu-programmer atxmega32a4u erase --force`  
`dfu-programmer atxmega32a4u flash /path/to/labrafirm_xxxx_xx.hex`  
(You'll need to replace the `/path/to/labrafirm_xxxx_xx.hex` bit with the actual path to your firmware file.