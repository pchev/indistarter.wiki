## Configuration

The first time you run indistarter you are presented to this screen:

![empty](https://raw.githubusercontent.com/wiki/pchev/indistarter/scr1.png)

Click the Edit/[[Setup]] menu to make a new profile for your equipment.   

All the options and the driver list are associate to the profile. So it is recommended you make as many profile as necessary to handle all your different configuration without having to fiddle with the setup every time you change a piece of equipment.

Then click the **Add driver** button to [select the drivers](Add-drivers) you need.

![drivers](https://raw.githubusercontent.com/wiki/pchev/indistarter/scr8.png)

A right click menu give you the option to rename a driver. This is useful to distinguish two same equipment connected to the same computer.

![rename](https://raw.githubusercontent.com/wiki/pchev/indistarter/scr7.png)

The same right click menu also let you remove a driver from the profile.

When done you are ready to start the server.

The configuration is saved automatically when you quit the program.   
The files are saved in `~/.config/indistarter/`

Some drivers change their name after connection to the device to include model, serial number or other informations. The program automatically change the driver name in the list after the first connection.

If you have more than one camera that use the same driver, you must process as follow the first time you create the configuration to allow the name to be changed for the right device:
- connect only one camera to the computer
- add the driver in indistarter
- click Start in indistarter to get the modified name
- click Stop
- connect the second camera to the computer
- add the second driver instance
- click Start

Once every camera name include it's model/serial number and this is saved in the configuration you can start normally with all the camera connected.
