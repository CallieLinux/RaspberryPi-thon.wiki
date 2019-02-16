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