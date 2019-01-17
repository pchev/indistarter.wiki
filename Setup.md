## Setup

Click the Edit/Setup menu to make a new profile for your equipment:

![new](https://raw.githubusercontent.com/wiki/pchev/indistarter/scr2.png)

You can fill other options for the indiserver:

![empty](https://raw.githubusercontent.com/wiki/pchev/indistarter/scr3.png)

- If the INDI software is not in your default PATH you can indicate here where to find indiserver and the drivers.
- For the additional command line options never use -f as it is used internally by indistarter, and do not include any driver.
- You can indicate a file that will log the indiserver messages. If empty the message are to stdout. Beware this file can be very big if you use the verbose option with a camera!
- Select if you want to start the server with this profile when indistarter is started. This is useful to setup everything automatically on a headless system.
- Select if you want to keep indistarter window on top of any other. This help to check if the driver are running in case of instabilities.
- You can start indiserver on another computer than the one running indistarter. In this case a ssh tunnel is established on port 7624 so you can use this tunnel to connect the applications to the driver.

