## Raspberry Pi Overview

A Raspberry Pi is small computer running a Linux operating system called Raspbian (based off of Debian). One of the reasons it's so popular is because of how easy it is to do physical computing. 

**Additional Reading**: https://www.raspberrypi.org/learning/parents-guide/physical/.

### HATs and pHATs

Raspberry Pi HATs (Hardware attached on top) are add-on boards that can attach to the GPIO pins and communicate with the Raspberry Pi automatically with any manual configuration. pHATs are the same as HATs, just sized for the smaller Pi Zero.

**Additional Reading**: https://www.raspberrypi.org/blog/introducing-raspberry-pi-hats/

## GPIO/I<sup>2</sup>C Overview

**GPIO** (General-Purpose Input/Output) pins can be easily configured for button inputs or to apply power to attachable devices. They can be detected or programmed by software (Python has a lot of libraries for this). 

**Additional Reading**: https://www.raspberrypi.org/documentation/usage/gpio/

**I<sup>2</sup>C** is a communication protocol that allows chips to talk to one another. Many Raspberry Pi add-ons use I<sup>2</sup>C to communicate with the Raspberry Pi.

**Additional Reading**: https://learn.adafruit.com/i2c-addresses/overview

## Connecting to the Raspberry Pi

You can use your Raspberry Pi as a computer by just connecting a monitor via HDMI and a keyboard and mouse via USB. If your Raspberry Pi has Wi-Fi enabled (Pi Zero v1.3 does not), you can also SSH into your Raspberry Pi using PuTTY (Windows) or the `ssh` command in your terminal (Linux/Mac).

Adafruit also makes a console cable to allows you to connect via serial (this is how it will be done in the workshop). The console cables provided in the workshop use the SiLabs driver.

A complete tutorial on connecting via the console cable can be found here: https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/overview. Links to OS-specific instructions are found below:

### Mac

See [Mac Software Installation Instructions](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/software-installation-mac) for more details but the necessary downloads are listed here:
- SiLabs Drivers: http://www.silabs.com/Support%20Documents/Software/Mac_OSX_VCP_Driver.zip

### Windows

See [Windows Software Installation Instructions](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/software-installation-windows]) for more details but the necessary downloads are listed here:
- PuTTY: http://www.putty.org/
- SiLabs Drivers: http://www.silabs.com/Support%20Documents/Software/CP210x_Windows_Drivers.zip

### Linux

Most Debian-based Linux flavors should have `screen` installed. Run `screen -v` to check if you already have `screen` installed. Use your OS's package manager to install screen if needed (e.g. `sudo apt-get install screen`)

See [Linux Software Installation Instructions](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/software-installation-linux) for more details.

## Touch pHAT Python library

Pimoroni creates a Python library for each pHAT. Walk through the [Getting Started with Touch pHAT](https://learn.pimoroni.com/tutorial/sandyj/getting-started-with-touch-phat) tutorial to learn more about it.

## Pearl Presses

Pearl Presses is a Simon Says based written in Python using the Touch pHAT library. You can find the Python script in the code section of this repo. 

Run the game using the command:

```shell
python PearlHacks/pearl_presses.py
```

You will be asked to press **Enter** (⏎) on the Touch pHAT. From there try your best to repeat an ever-growing sequence of LED lights the pHAT flashes for you.

### Hack the game

Try enhancing the Python game to:
* Print the game's sequence and the sequence the player entered to show where the player messed up.
* Display an animation sequence when the game starts so that the player has more time to get ready.
* Keep track of the high score so the player can try to beat it.
* Add a timer to limit how much time a player has to try to repeat the sequence.
* Let the player choose different difficulty levels (less LEDs in play, less time to respond, faster LED displays, etc.) to vary the game play.

## Other Uses
Raspberry Pi can be used for many things, from being used a game controller to controlling a home automation system. Check out more projects to try:
* [Raspberry Pi Projects](https://projects.raspberrypi.org/en/)
* [Adafruit Learning Projects](https://learn.adafruit.com/category/raspberry-pi)
