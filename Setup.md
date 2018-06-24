To program the Sprite, we'll use a version of [Energia](http://energia.nu/faqs/), a program adapted from the [Arduino](https://en.wikipedia.org/wiki/Arduino) [development environment](https://en.wikipedia.org/wiki/Integrated_development_environment). NOTE: workshop participants may have access to computers where setup has been completed by the facilitators. All others should follow these instructions.

**Windows:**
* [Download the LaunchPad drivers for Windows](https://github.com/energia/Energia/raw/gh-pages/files/EZ430-UART.zip)
* [Download Energia for Windows](https://s3.amazonaws.com/KickSat/Energia-KickSat-Windows.zip)

**Mac:**
* [Download the LaunchPad drivers for OS X](https://github.com/energia/Energia/raw/gh-pages/files/MSP430LPCDC-1.0.3b.zip)
* [Download Energia for OS X](https://s3.amazonaws.com/KickSat/Energia-KickSat-Mac.zip)

Follow the installer instructions for the LaunchPad drivers, which will allow you to program for the Sprite. Windows users may need help from the workshop facilitators to determine whether the 32-bit (DPinstall.exe) or 64-bit (DPinstall64.exe) installer should be used.

Plug the Sprite onto the board labeled KickSat on top of the LaunchPad board (if it hasn't already been prepared by workshop facilitators), and connect the LaunchPad to your computer via USB. You'll probably see some indication that your computer is loading up the driver you installed above.

Now unzip the Energia folder, and double click on "energia.exe" icon to run Energia.

Once you have Energia open, make sure the correct microcontroller is selected. Click Tools->Board and make sure "Launchpad w/ cc430f5137" is selected.

[[https://raw.githubusercontent.com/NateNeumann/sprite/master/img/blink-code.png|alt=select-board]]

On Windows, you should also make sure a COM port is selected. Click on "Serial" in the Tools menu to see what the choices are. Energia for the Sprite seems to prefer COM3. Check a box to the left of any other COM port you see in the Serial menu, if you can't see COM3 listed. If nothing is showing up, or nothing is working as described, a workshop facilitator should be able to help you.