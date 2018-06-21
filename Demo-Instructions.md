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

Now, you can plug the Sprite onto the LaunchPad, and connect the LaunchPad to your computer via USB.


## Getting Started

### Your First Program on the Sprite: LED Blink
To start, let's take a look at a sample function built into Energia. 

1. Click the "Open" button with the up-arrow at the top of the Energia window. Mouse over "1. Basics", and then select the "Blink" demo.
[[https://github.com/NateNeumann/sprite/img/open-blink.png|alt=open-blink]]

2. The "Blink" demo has two functions already programmed: "setup" and "loop". Both are "void", meaning they don't return any values. All Arduino/Energia programs have these two functions -- the function "setup" runs exactly once when the microprocessor is switched on, after which the function "loop" will repeat endlessly until it the microprocessor is turned off. 
[[https://github.com/NateNeumann/sprite/img/blink-code.png|alt=blink-code]]

3. This program is written with several Arduino-specific functions, so don't worry if they don't look familiar.
Stepping through the code, you'll see that it first sets up Pin 14 on the Sprite board to receive output. Then, in the loop function, it sets Pin 14 to high output and low output, delaying for 1000 milliseconds in between. 

 The digitalWrite() function sets the output voltage for the pin in question on the board. Setting the output to HIGH directs 3.3V to the pin (making the LED light up), while setting it to LOW sets it to 0V (turning it off).

On the Sprite, the LED is connected to pin 5. ***Change all the instances of "14" in the file to "5" so we are directing current to the correct pin.***
Let's say we also want to make the light blink faster, say, **changing the delay between toggling on and off from 1000 ms to 500 ms.** How might we go about doing that?

4. When you are ready to test your code, first, hit the "Verify" button with the check mark in the upper left. This will _compile_ your code -- basically, turn it from words into something the computer can read. In doing so, it will make sure that you don't have any syntax errors and your code will run.

# TODO: If it doesn't verify
[[https://github.com/NateNeumann/sprite/img/blink-verify.png|alt=blink-verify]]


5. Now you're ready to run your code on the Sprite! Make sure that your Sprite is plugged into the programmer, and that the programmer is connected to your computer via USB. Then, click the "Upload" button with the right-pointing arrow on it! You'll see the process at the bottom of Energia, and then after a few moments, you should see the LED start blinking on your Sprite!

# TODO: INSERT PHOTO HERE

## Your Next Program!
Now you're ready to program on the Sprite! Feel free to pursue your own projects, or try our Coding Challenge below.


### Coding Challenge: Accelerometer-Based LED










4. To make sure our code compiles without any errors, click the "Verify" button (the round check mark button at the upper left of the Energia window).

    ![Verify](https://s3.amazonaws.com/KickSat/GitHub+Wiki+Pictures/HowTo_Verify.png)

5. Now we're ready to load our code onto the Sprite. Click the "Upload" button (located to the right of the "Verify" button).

    ![Upload](https://s3.amazonaws.com/KickSat/GitHub+Wiki+Pictures/HowTo_Upload.png)

6. After a few seconds, you should see the green LED on the Sprite illuminate, then turn on and off once per second.

    ![Blink](https://s3.amazonaws.com/KickSat/GitHub+Wiki+Pictures/HowTo_Blink.jpg)
