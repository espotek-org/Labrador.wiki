# Building the desktop interface
## Building on Linux

Please note that a 32-bit Linux binary is not built automatically by the server, but the following set of commands should get you a working version of Labrador on Ubuntu and variants (Lubuntu, Xubuntu, Kubuntu etc.)

```
sudo apt-get update
sudo apt-get install build-essential 
sudo apt-get install pkg-config
sudo apt-get install git
sudo apt-get install qtbase5-dev
sudo apt-get install qtchooser
sudo apt-get install qt5-qmake
sudo apt-get install qtbase5-dev-tools
sudo apt-get install libusb-1.0-0-dev 
sudo apt-get install libfftw3-dev
sudo apt-get install libeigen3-dev
cd ~
git clone https://github.com/espotek-org/Labrador
cd ~/Labrador/Desktop_Interface
QT_SELECT=qt5 qmake
make
sudo make install
sudo ldconfig
labrador
```

The Raspberry Pi bootstrap script (see below) performs these commands and should also work on Ubuntu and variants.

If you're having any issues, please [file a bug report](https://github.com/espotek-org/Labrador/issues) and we can work together to update the wiki.

### Raspberry Pi Build

***Please note that Raspbian version 9 (Stretch) or later is required to install this software.***

To install Labrador on the Raspberry Pi, open a terminal and paste the following command:
```
wget -O /tmp/labrador_bootstrap_pi https://raw.githubusercontent.com/espotek-org/Labrador/master/labrador_bootstrap_pi && sudo chmod +x /tmp/labrador_bootstrap_pi && sudo /tmp/labrador_bootstrap_pi
```

This will automatically download, compile and install the latest version of the Labrador software from source. The whole process will take around 20-30 minutes, so don't forget to pack a snack!  
After running it, a desktop entry will appear for the Labrador software (under Education), and running the `labrador` command from the terminal will launch the software interface.

### Creating a Debian package

Continuing the instructions from above, you will additionally need to install the `debhelper` package.  Then run `dpkg-buildpackage` from the `Desktop_Interface` directory.  If everything is successful, you will have a file named `espotek-labrador_<version>_<arch>.deb` in the parent directory (replace `<version>` and `<arch>` with appropriate values) which can be installed using `dpkg`:

```
sudo apt-get install debhelper
cd ~/Labrador/Desktop_Interface
DEB_BUILD_OPTIONS=nostrip dpkg-buildpackage -b -j1
cd ..
sudo dpkg -i espotek-labrador_<version>_<arch>.deb
```

The `DEB_BUILD_OPTIONS=nostrip` part is optional; it leaves the symbols in case you need them for debugging, and skips creating a separate debug-symbols package.  The `-j1` part is also optional; it may be needed on Raspberry Pi or other resource-limited computers to build using only a single CPU core.
## Building on macOS
Most of the commands in this section are sourced from the [workflow file for macOS](https://github.com/espotek-org/Labrador/blob/master/.github/workflows/mac.yml) with minor edits.
For reference, Github runs this workflow file to generate the macOS package on the [releases page](https://github.com/espotek-org/Labrador/releases).

First, run the following homebrew command to install prerequisite packages:
```
brew install fftw libomp qt@5 libusb eigen
```
Then, navigate to the `Desktop_Interface` directory of this repo, open `Labrador.pro` with a text editor, remove the following line from the `MAC OSX BUILD ONLY` section
```
INCLUDEPATH += $$system(brew --prefix)/include
```
and replace it with
```
INCLUDEPATH += $$system(echo "$(brew info fftw | grep -oE '^/usr/\S+')")/include
INCLUDEPATH += $$system(echo "$(brew info libomp | grep -oE '^/usr/\S+')")/include
```
These two lines point the compiler to `fftw` and `libomp` header files.  This is necessary for `fftw` because, for unknown reasons, the compiler isn't able to find these files in `$$system(brew --prefix)/include` even if they are in it.  This is necessary for `libomp` because it is a "keg-only" homebrew package, meaning it isn't automatically copied into directories (such as `$$system(brew --prefix)/include`) that are widely-visible to programs running on the computer.  Lastly, the removal of `$$system(brew --prefix)/include` from `INCLUDEPATH` ensures that the compiler doesn't find any files in it that are incompatible with the build.

Next, still in the `Desktop_Interface` directory, run 
```
"$(brew info qt@5 | grep -oE '^/usr/\S+')"/bin/qmake Labrador.pro
make
```
The first command is essentially `qmake Labrador.pro` with the assurance that the invoked `qmake` comes from version 5 of Qt.
The `make` command will take a minute or so and build the app in a subdirectory, `Labrador.app`, of `Desktop_Interface`.
After `make` finishes, navigate to `Labrador.app/Contents/MacOS/` and run
```
cp ../../../build_mac/libdfuprog/lib/libdfuprog-0.9.dylib . 
```
(note the period at the end!), which copies a library that the app depends on into a location where the app can find it.
Finally, from within `Labrador.app/Contents/MacOS/`, run `./Labrador` to start the app.

### Debug version
To build a version of the macOS app that can be debugged using, e.g., `lldb`, first clean the build if necessary by running `make clean` and `make distclean` from within the `Desktop_Interface` directory.
Then, run the same commands as stated above with the substitution ~~`.../bin/qmake Labrador.pro`~~->`.../bin/qmake -config debug Labrador.pro`.

# Building the firmware
It is possible to compile custom versions of the firmware and flash them to your Labrador.  Windows users may be able to do this using Atmel Studio and the .cproj file in /Labrador/AVR_Code/USB_BULK_TEST.  However, this option is not available to Mac and Linux users, so an alternative Makefile-based firmware compilation method is described below.

The Makefile in /Labrador/AVR_Code/USB_BULK_TEST was generated from the .cproj file in that directory by calling [this script](https://github.com/noctarius/as2make/) as 

``` ./as2make --output-name=labrafirm_new --toolchain=$PREFIX --toolchain-prefix=avr- --dfp-sdk=$XMEGAA_DFP --project=./USB_BULK_TEST.cproj ```

where `$XMEGAA_DFP` points to a file downloaded from http://packs.download.atmel.com/ that is only required for the Makefile generation, not to run the Makefile.  Also, `$PREFIX` is the location of the GNU AVR Tools mentioned below.

The only notable difference in the Makefile included in this repo relative to that produced by as2make is `-funsigned-char` -> `-fsigned-char`.  Without this edit, the firmware can compile, but doesn't function properly (see [#245](https://github.com/espotek-org/Labrador/issues/245)).

Steps to make the Makefile functional are as follows:
<ul>
<li> download and build the GNU AVR Tools listed below by following the instructions <a href=https://avrdudes.github.io/avr-libc/avr-libc-user-manual/install_tools.html>here</a>:  </li>
   <ul>
      <li> binutils
        <ul>
	   <li> most recent version known to work for this project: binutils-2.45.tar.bz2 from <a href=https://sourceware.org/pub/binutils/releases/>here</a> </li>
           <li> On mac, installation may fail if the build script finds the apple-supplied version of gcc.  The homebrew version allows the build to work.   If necessary, download it <a href="https://formulae.brew.sh/formula/gcc">here</a> and point the build script to it by setting the <code>CC</code> environment variable appropriately, e.g., via <code>export CC=/usr/local/opt/gcc@12/bin/gcc-12</code> or a similar command. </li>
        </ul>
      <li> avr-gcc
          <ul>
  		<li> most recent version known to work for this project: gcc-15.2.0.tar.gz from <a href=https://mirrorservice.org/sites/sourceware.org/pub/gcc/releases/>here</a> </li>
		<ul>
			<li> on mac, updates to the Xcode command line tools may compel use of a more recent version in the future. </li>
		</ul>
	    </ul>
     <li> avr-libc
	<ul>
		<li> If the environment variable <code>$CC</code> was set for the binutils build, it should be unset before the avr-libc build so that the new version of gcc in <code>$PREFIX/bin</code> is found </li> 
		<li> most recent version known to work for this project: avr-libc-2.2.1.tar.bz2 asset from <a href=https://github.com/avrdudes/avr-libc/releases>here</a> </li>
	</ul>
    </ul>
 
<li> In line 11 of the Makefile, set <code>AVRDIR</code> to whatever <code>$PREFIX</code> was set to for the build process. </li>
<li> navigate to /Labrador/AVR_Code/USB_BULK_TEST on the command line, type <code>make all</code>, and hit enter, which on mac will probably produce errors that can be resolved by making the following changes in USB_BULK_TEST/src: </li>
   <ul>
      <li> add
<pre><code>volatile unsigned char cali_value_positive_gradient;
volatile unsigned char cali_value_negative_gradient;</code></pre>
       to the top of tiny_calibration.c </li>
   <li> prepend <code>extern</code> to the declarations of these variables in tiny_calibration.h, as in
<pre><code>extern volatile unsigned char cali_value_positive_gradient;
extern volatile unsigned char cali_value_negative_gradient;</code></pre>
</li>
<li> comment-out <code>udd_ctrl_request_t udd_g_ctrlreq;</code> on line 168 of main.c </li>
<li> prepend "void" to the definition of <code>tiny_calibration_first_sof</code> in src/tiny_calibration.c </li>
<li> make the following casting edits in src/ASF/common/services/usb/udc/udc.c </li>
	<ul>
		<li> line 1105 -> <code> udd_set_setup_payload((uint8_t *) &uds, udd_g_ctrlreq.req.wLength); </code> </li>
		<li> line 1215 -> <code> udd_set_setup_payload((uint8_t *) &firmver, udd_g_ctrlreq.req.wLength); </code> </li>
			<ul>
				<li> these changes were motivated by compiler errors, the fact that similar casts to <code>(uint8_t *)</code> are made elsewhere in udc.c, and the fact that gcc on some platforms (e.g., Ubuntu 24.04) doesn't produce compiler errors for these lines and presumably implicitly casts the pointers to <code>(uint8_t *)</code> </li>
			</ul>
	</ul>
</ul>

Lastly, on any platform besides Windows, the line defining <code>SINGLE_ENDPOINT_INTERFACE</code> should be uncommented in globals.h <a href=https://github.com/espotek-org/Labrador/issues/260>(#260)</a>.  Referring to the variant identifiers <code>_0{1,2}.hex</code> in <a href=https://github.com/espotek-org/Labrador/tree/master/Desktop_Interface/resources/firmware>the firmware releases</a>, if this line is commented out, the build produces an <code>01</code> variant, and otherwise the build produces an <code>02</code> variant.

The newly compiled firmware version labrafirm_new.hex can be flashed to the device as described in https://github.com/espotek-org/Labrador/wiki/Troubleshooting-Guide#manual-firmware-recovery
