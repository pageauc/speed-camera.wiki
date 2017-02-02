### menubox.sh
You can use menubox.sh to manage most aspects of running speed-cam.py.  To run menubox.sh from logged in SSH or RPI desktop terminal session perform the following commands

    cd ~/rpi-speed-camera
    ./menubox.sh

***Note*** If you do not get menu box lines displayed in a putty SSH session. Open the top left putty window icon and select, Change Settings, Window, Translation, UTF-8 from pull down menu, then apply.  To make this the default putty, prior to apply select session, default then apply. 
   
Navigate menu using keyboard up/down arrow keys or press menu option letter to highlight menu item, then press Enter key to select option.  Alternatively you can highlight menu item then press tab highlight selection, then press Enter key.

Screen shot of speed-cam main menu 
![menubox main menu](https://github.com/pageauc/rpi-speed-camera/blob/master/menubox.png)

### Configuration Settings  
speed-cam.py and webserver.py variable values are stored in the config.py file and are imported
when speed-cam.py or webserver.py is run.  Use the nano editor to modify these settings
per the comments.  Most settings should be OK and should not need to be
changed. Others may need to be fine tuned.  The openCV settings most
likely won't need to be changed unless you are familiar with them.

Note if log_data_to_file is set it will save tracking data to a .csv file
in the same folder as speed-cam.py  eg speed-cam.csv This file is used for generating web pages using the makehtml.py script.