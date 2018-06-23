## Setup

The Sprite is basically a self-contained computer, which we will connect to and program using a base called the [LaunchPad](https://en.wikipedia.org/wiki/TI_MSP430#MSP430_Launchpad). 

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

But what if it doesn't verify? You'll see some messages from Energia that can be unclear. But it will most likely tell you which lines were a problem. Did you accidentally erase a parenthesis? Do the lines with commands all have semicolons at the end? When you changed a number, did you change it into another properly-formatted number? How about the Energia commands like digitalWrite -- did you accidentally add or delete a character? Note that the text on a line after "//" is not actually anything Energia reads; did you accidentally delete one or both of the slashes, or break the comment into two lines with the second one not starting with "//"? Programming tools can be very picky about these kinds of things.

[[https://raw.githubusercontent.com/NateNeumann/sprite/master/img/blink-verify.png|alt=blink-verify]]


5. Now you're ready to run your code on the Sprite! Make sure that your Sprite is plugged into the programmer, and that the programmer is connected to your computer via USB. You should see a green LED lit on the lowest of the three boards, the Launchpad. Then, click the "Upload" button with the right-pointing arrow on it! You'll see messages appearing in the bottom pane of Energia, and then after a few moments, you should see the LED start blinking on your Sprite!

# TODO: INSERT PHOTO HERE

## Your Next Program: Make it say "Hello, World!"

"Hello, World!" is an idea recognized by coders all around the world. [It usually refers to the first program anybody writes in learning a new programming language](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program). Making a program "say something" is usually the simplest program you can write, to see anything working at all. We started with blinkng an LED only because it's even simpler.

You can make the Sprite do more than blink: it can write messages to you. This feature can be very useful in debugging a program. It allows you to put a kind of "magnifying glass" over a small portion of your code, to see things from the point of view of the computer when it's executing the instructions in that code-portion.

Find the magnifying glass in Energia. It's toward the upper right of Energia's window, in the tool bar. Hovering the mouse pointer over it, it should say something like "Serial Monitor". Click on that. You should see a new window pop up.

Now click on the "New File" icon (a dog-eared page icon toward the left of the tool bar.) Type in the following code:


```

void setup()
{
    serialBegin (9600);    // set the speed of output

    Serial.println ("Hello, World!");
}

void loop()
{
   // do nothing
}

```

Verify the code as before, and then load it on the Sprite to run it as you did before. See the output on the Serial Monitor?

You might try moving the "Hello, World!" println command into the loop, and running again. Is that scrolling too fast for you. Well, from the blink demo, you already know how to add a delay.

Now you've learned a lot about how to program on the Sprite! Feel free to pursue your own projects, or try our Coding Challenge below.


### Coding Challenge: Accelerometer-Based LED Blinking

Let's do something a little more fun: let's make the Sprite's LED blink rate vary according to how it's being moved and handled. But how would the Sprite know it was being moved?

There are instruments on the Sprite board, small as it it, that can tell a Sprite program something about how the Sprite is being moved. There's a magnetometer, for example. Maybe you could get a compass reading.

But there is also a "gyro". It doesn't actually spin, though. Down inside the "gyro" chip there are tiny plank-like elements that bend very slightly in response to the accelerations caused when the Sprite is being pushed in one way or another. Such bending can be turned into electrical signals. [Piezoelectric](https://en.wikipedia.org/wiki/Piezoelectricity) effects make this signaling possible even at very small scales. At a scale close to cellular scale, piezoelectricity in bones is what actually stimulates bone growth and repair, which is why exercise is important for maintaining bone mass as we get older. 

Could we use the Sprite's"gyro" chip to make the Sprite flash an LED differently when it felt it was being moved?

Take a look at the [GyroDemo code](https://github.com/NateNeumann/sprite/blob/master/Test_Code/GyroDemo/GyroDemo.ino). It looks pretty intimidating. What are all those numbers in that table at the beginning? They relate to radio transmissions of gyro signals. We don't really need them. And this is often how we can learn from other people's code: get rid of what's not interesting for the problem we want to solve, and cut the code down to size.

Copy that code and just delete the tables of numbers. Also delete anything that seems obviously related to radio transmission. You can also get rid of everything after "float wz ..." because that's just for formatting a radio message.

What's left after getting rid of radio-signal code will be code that writes to the Serial Monitor we saw in the Hello World exercise. It just writes three numbers -- the Sprite's sense of acceleration along three axes, x, y and z (relative to itself, not the world.) These numbers may be "noisy" -- a little random, or systematically wrong in a small way. They won't be precise. But we don't need them to be perfect. We're interested in changes of orders of magnitude in these readings: like when the Sprite gets shaken, or dropped.

Verify this reduced version of the GyrdoDemo code and load it onto the Sprite. Watch it run. Pick the Sprite up and shake it around a little bit -- while still leaving it connected by the USB cable, of course. What happens to the numbers scrolling by? How might you use one or more of those numbers to change the blink rate of the Sprite's LED? Go back to the blink demo code we started with, and just paste the blink-related code into this program, putting lines in what seem to be the right places (in both setup() and in loop().) Think about what's harder: to make it blink faster when moved, or slower when moved? Try different ideas.





