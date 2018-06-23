## Setup

The Sprite is basically a self-contained computer, which we will connect to and program using a base called the [LaunchPad](https://en.wikipedia.org/wiki/TI_MSP430#MSP430_Launchpad). 

To program the Sprite, we'll use a version of [Energia](http://energia.nu/faqs/), a program adapted from the [Arduino](https://en.wikipedia.org/wiki/Arduino) [development environment](https://en.wikipedia.org/wiki/Integrated_development_environment)energia. NOTE: workshop participants may have access to computers where setup has been completed by the facilitators. All others should follow these instructions.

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


## Getting Started

### Your First Program on the Sprite: LED Blink
To start, let's take a look at a sample function built into Energia. 

1. Click the "Open" button with the up-arrow at the top of the Energia window. Mouse over "1. Basics", and then select the "Blink" demo.
[[https://raw.githubusercontent.com/NateNeumann/sprite/master/img/open-blink.png|alt=open-blink]]

2. The "Blink" demo has two procedures already programmed into Energia: "setup" and "loop". Both are "void", meaning they don't return any values. All Arduino/Energia programs have these two functions. The function "setup" runs exactly once when the microprocessor is powered on. The function "loop" will repeat endlessly until the microprocessor loses power. 
[[https://raw.githubusercontent.com/NateNeumann/sprite/master/img/blink-code.png|alt=blink-code]]

3. This program is written with several Arduino-specific functions, so don't worry if they don't look familiar.
Stepping through the code, you'll see that it first sets up Pin 14 on the Sprite board to receive output. Then, in the loop function, it sets Pin 14 to high output and low output, delaying for 1000 milliseconds in between. 

 The digitalWrite() function sets the output voltage for the pin in question on the board. Setting the output to HIGH directs 3.3V to the pin (making the LED light up), while setting it to LOW sets it to 0V (turning it off).

On the Sprite, however, the LED is connected to pin 5. ***Change all the instances of "14" in the file to "5" so we are directing current to the correct pin.***
Let's say we also want to make the light blink faster, say, **changing the delay between toggling on and off from 1000 ms to 500 ms.** How might we go about doing that?

4. When you are ready to test your code, first, hit the "Verify" button with the check mark in the upper left. This will _compile_ your code -- basically, turn it from the text you see in the editing panel into instructions the microprocessor can execute. In doing so, it will make sure that you don't have any syntax errors and your code will run.

But what if it doesn't verify? You'll see some messages from Energia that can be unclear. But it will most likely tell you which lines were a problem. Did you accidentally erase a parenthesis? Do the lines with commands all have semicolons at the end? When you changed a number, did you change it into another number? How about the Energia commands like digitalWrite -- did you accidentally add or delete a character? 
[[https://raw.githubusercontent.com/NateNeumann/sprite/master/img/blink-verify.png|alt=blink-verify]]


5. Now you're ready to run your code on the Sprite! Make sure that your Sprite is plugged into the programmer, and that the programmer is connected to your computer via USB. You should see a green LED lit on the lowest of the three boards, the Launchpad. Then, click the "Upload" button with the right-pointing arrow on it! You'll see messages appearing in the bottom pane of Energia, and then after a few moments, you should see the LED start blinking on your Sprite!

# TODO: INSERT PHOTO HERE

## Your Next Program!
Now you're ready to program on the Sprite! Feel free to pursue your own projects, or try our Coding Challenge below.


### Coding Challenge: Accelerometer-Based LED








