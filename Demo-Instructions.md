## Setup

The Sprite is basically a self-contained computer, which we will connect to and program using a base called the LaunchPad.

To program the Sprite, we'll use Energia, a program adapted from the [Arduino](www.arduino.cc) development environment. 

**Windows:**
* [Download the LaunchPad drivers for Windows](https://github.com/energia/Energia/raw/gh-pages/files/EZ430-UART.zip)
* [Download Energia for Windows](https://s3.amazonaws.com/KickSat/Energia-KickSat-Windows.zip)

**Mac:**
* [Download the LaunchPad drivers for OS X](https://github.com/energia/Energia/raw/gh-pages/files/MSP430LPCDC-1.0.3b.zip)
* [Download Energia for OS X](https://s3.amazonaws.com/KickSat/Energia-KickSat-Mac.zip)

Follow the installer instructions for the LaunchPad drivers, which will allow you to program for the Sprite, and then unzip the Energia folder, and double click on "energia.exe" icon to run Energia.

Once you have Energia open, make sure the correct microcontroller is selected. Click Tools->Board and make sure "Launchpad w/ cc430f5137" is selected.
[[https://github.com/NateNeumann/sprite/img/select-board.png|alt=select-board]]


## Getting Started

### Your First Program on the Sprite: LED Blink
To start, let's take a look at a sample function built into Energia. 

1. Click the "Open" button with the up-arrow at the top of the Energia window. Mouse over "1. Basics", and then select the "Blink" demo.
[[https://github.com/NateNeumann/sprite/img/open-blink.png|alt=open-blink]]

2. The "Blink" demo has two functions already programmed: "setup" and "loop". Both are "void", meaning they don't return any values. All Arduino/Energia programs have these two functions -- the function "setup" runs exactly once when the microprocessor is switched on, after which the function "loop" will repeat endlessly until it the microprocessor is turned off. 
[[https://github.com/NateNeumann/sprite/img/blink-code.png|alt=blink-code]]

3. This program is written with several Arduino-specific functions, so don't worry if they don't look familiar.
Stepping through the code, you'll see that it first sets up Pin 14 on the Sprite board to receive output. Then, in the loop function, it sets Pin 14 to high output and low output, delaying for 1000 milliseconds in between. 

 The digitalWrite() function sets the output voltage for the pin in question on the board. On the Sprite, the LED is connected to pin 5. Setting the output to HIGH directs 3.3V to the pin (making the LED light up), while setting it to LOW sets it to 0V (turning it off).










3. Looking at the source code, you'll notice two functions - "setup" and "loop". This is how all Arduino/Energia programs are structured. The setup code will run one time when the microcontroller first starts up. The loop code will then run repeatedly until the microcontroller is powered off. The code we've just opened is configured to blink an LED attached to pin 14, but on the Sprite the LED is attached to pin 5. Let's replace the three instances of "14" with "5".

    ![Blink](https://s3.amazonaws.com/KickSat/GitHub+Wiki+Pictures/HowTo_Blink.png)

4. To make sure our code compiles without any errors, click the "Verify" button (the round check mark button at the upper left of the Energia window).

    ![Verify](https://s3.amazonaws.com/KickSat/GitHub+Wiki+Pictures/HowTo_Verify.png)

5. Now we're ready to load our code onto the Sprite. Click the "Upload" button (located to the right of the "Verify" button).

    ![Upload](https://s3.amazonaws.com/KickSat/GitHub+Wiki+Pictures/HowTo_Upload.png)

6. After a few seconds, you should see the green LED on the Sprite illuminate, then turn on and off once per second.

    ![Blink](https://s3.amazonaws.com/KickSat/GitHub+Wiki+Pictures/HowTo_Blink.jpg)
