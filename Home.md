## First configuration

The first time you run indistarter you are presented to this screen:

[[https://github.com/pchev/wikiimages/blob/master/indistarter/scr1.png|alt=indistarter]]

Click the Setup menu to make a new profile for your equipement:

[[https://github.com/pchev/wikiimages/blob/master/indistarter/scr2.png]]

You can fill other options for the indiserver:

[[https://github.com/pchev/wikiimages/blob/master/indistarter/scr3.png]]

- Select if you want to start the server with this profile when indistarter is started. This is useful to setup everything automatically on a headless system.
- Select if you want to keep indistarter window on top of any other. This help to check if the driver are running in case of instabilities.
- You can start indiserver on another computer than the one running indistarter. In this case a ssh tunnel is established on port 7624 so you can use this tunnel to connect the applications to the driver.
- For the additional command line options never use -f as it is used internally by indistarter, and do not include any driver.

