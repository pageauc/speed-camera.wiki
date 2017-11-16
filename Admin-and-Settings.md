### menubox.sh
You can use menubox.sh to manage most aspects of running speed-cam.py and webserver.py.  To run menubox.sh from logged in SSH or RPI desktop terminal session perform the following commands

    cd ~/speed-camera
    ./menubox.sh

***Note*** If you do not get menu box lines displayed in a putty SSH session. Open the top left putty window icon and select, Change Settings, Window, Translation, UTF-8 from pull down menu, then apply.  To make this the default putty, prior to apply select session, default then apply. 
   
Navigate menu using keyboard up/down arrow keys or press menu option letter to highlight menu item, then press Enter key to select option.  Alternatively you can highlight menu item then press tab highlight selection, then press Enter key.

Screen shot of speed-cam main menu 
![menubox main menu](https://github.com/pageauc/rpi-speed-camera/blob/master/menubox.png)

### Configuration Settings  
speed-cam.py and webserver.py variable values are stored in the config.py file and are imported
when speed-cam.py or webserver.py is run.  Use the nano editor to modify these settings
per the comments.  Most settings should be OK and should not need to be
changed. Others may need to be fine tuned.  The openCV settings most likely won't need to be changed unless you are familiar with them.

To accommodate different raspberry pi's there are four template files called.  The default setting uses the 480 config.py

* [config.py.240](https://github.com/pageauc/rpi-speed-camera/blob/master/config.py.240)  - This takes 240p SD standard definition video stream and 320x240 speed images that is best choice for single core RPI (Use this with 320x240 resolution web cam's)
* Default - [config.py.480](https://github.com/pageauc/rpi-speed-camera/blob/master/config.py.480)  - This takes 480p SD standard definition video stream and 640x480 speed images that is best with a single core RPI (Use this with 640x480 resolution web cam's)
* [config.py.720](https://github.com/pageauc/rpi-speed-camera/blob/master/config.py.720)  - This takes a 720p HD high definition video stream and 1280x720 speed images that works best with a quad core RPI
* Experimental - [config.py.1080](https://github.com/pageauc/rpi-speed-camera/blob/master/config.py.1080)  - This takes a 1080p HD video stream and 1920x1080 speed images that works best with a quad core RPI

To replace existing config.py with one of the templates above, from a logged in SSH or terminal session

    cd ~/speed-camera
    cp config.py config.py.bak
    cp config.py.240 config.py

or 

    cp config.py.720 config.py

Note if log_data_to_file is set it will save tracking data to a speed-cam.csv file
in the same folder as speed-cam.py  eg speed-cam.csv This file is used for generating web pages using the makehtml.py script.

[How to Calibrate](https://github.com/pageauc/rpi-speed-camera/wiki/Calibrate-Camera-for-Distance)