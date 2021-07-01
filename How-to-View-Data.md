* [View Console Verbose Logging](https://github.com/pageauc/speed-camera/wiki/How-to-View-Data#view-console-verbose-logging)   
* [View OpenCV Video Window](https://github.com/pageauc/speed-camera/wiki/How-to-View-Data#view-opencv-video-window)  
* [How to View Images and or data from a Web Browser](https://github.com/pageauc/speed-camera/wiki/How-to-View-Data#how-to-view-images-and-or-data-from-a-web-browser)  
* [View Speed Images on a Web Browser](https://github.com/pageauc/speed-camera/wiki/How-to-View-Data#view-speed-images-on-a-web-browser)  
* [View Combined image/data html pages on a Web Browser](https://github.com/pageauc/speed-camera/wiki/How-to-View-Data#view-combined-imagedata-html-pages-on-a-web-browser)  
## View Console Verbose Logging
Edit/Review config.py using nano or menubox.sh to verify the following variable settings (defaults) 

    vervose = True
    gui_window_on = False

then start speed-cam.py 

    cd ~/speed-camera   
    ./speed-cam.py

When motion is being tracked the detailed logging information will be displayed.

## View OpenCV Video Window

The opencv video window needs to run from the Raspberry Pi GUI Desktop.  This can be done from an attached monitor or using a remote VNC session from another computer on the network.

Edit/Review config.py using nano or menubox.sh to verify the following variable settings (defaults) 

    gui_window_on = True    
    show_thresh_on = True    
    show_crop_on = False    (This is a color motion crop area and is optional)    
 
From the Raspberry Pi desktop open a terminal session.  In the terminal session run speed-cam.py per the following

    cd ~/speed-camera    
    ./speed-cam.py    

The opencv video windows should open and display the camera view with the motion area displayed in a stationary line box. When motion is being tracked it will be highlighted with a moving box (default) or center circle.  See config.py motion settings for other variables to control text size etc.

When done reviewing camera video highlight the main video window and press q or press ctrl-c in the terminal window

It is recommended GUI desktop method be used for trouble shooting only since it will slow performance especially when using a VNC remote session.

## How to View Images and or data from a Web Browser

You can view speed images or speed data html pages created by makehtml.py on another computer connected to the same local area network (LAN) as the RPI running speed-cam.py or from the RPI running speed-cam.py via the RPI desktop web browser.  
Sample screen shots of web browser displays and reports

![Speed Camera Web Recent View](https://github.com/pageauc/speed-camera/blob/master/speed_web_recent.png)
![Speed Camera Web html speed list Report](https://github.com/pageauc/speed-camera/blob/master/speed_web_reports.png)
![Speed Camera Web Recent View](https://github.com/pageauc/speed-camera/blob/master/speed_web_recent.png)


The easiest way to view images or html web page data is via a web browser after starting the webserver using menubox.sh 

* Open SSH or desktop terminal session.
* Start menubox.sh

    cd ~/speed-camera    
    ./menubox.sh    

^ Check settings to make sure variable log_data_to_file = True  (default)
* From menubox menu speed-cam.py and capture speed data. A PID will indicate process is running.
* From menubox menu pick Start Webserver the PID will indicate process is running.

## View Speed Images on a Web Browser
* You can view images as they are produced by entering the web URL:Port indicated in webserver menu pick.  eg 192.168.1.233:8080  (your numbers will be different) into the URL bar of a network connected PC/device web browser.  When the page comes up select images menu item in right iframe menu.  A new web page will show the speed images.  Refresh the page to update images.

## View Combined image/data html pages on a Web Browser
* From menubox Run the View CSV menu pick to review contents of the speed-cam.csv file
* You must have a least 3 csv entries but more is better
* Once there is csv and associated images run the Web Pages Menu Pick.  This will generate html pages in the html folder.
* Select and run Start webserver menu pick. On startup it will display a message showing the IP:port required to access the speed-cam,py data.  Write this down.
* From a computer web browser on the same local area network type the IP:port Eg 192.168.1.121:8080 or http://192.168.1.121:8080 in the URL box.  If successful you will see the web pages for the speed camera.  Selecting a right pane page link will display data in Left iframe pane.  Click on image to view full size image in new browser tab.
* You can bookmark the speed camera web link for easier future access (assuming the RPI IP address does not change)
* To update the display rerun the menubox.sh Web Pages Menu Pick again.  This will update the web pages with any new data and images.
* You can modify the speed-cam webserver.py settings using the menubox.sh settings menu or by manually editing config.py using nano. webserver variable settings will be near the bottom of the config.py file.
* When done you can stop the webserver.py and/or speed-cam.py from menubox.sh or exit and log out and the speed camera will continue to collect data after logging out of the ssh or terminal session since menubox.sh will start these processes in the background.  
* If you want to periodically update the html pages you will need to add a crontab entry to periodically run makehtml.py 

[How to Start on Boot]( https://github.com/pageauc/rpi-speed-camera/wiki/How-to-Start-on-Boot) 




    
 
