### Requirements
Requires a Raspberry Pi computer with a RPI camera module installed, configured
and tested to verify it is working. I used a RPI model B2 but a B+ , 3 or 
earlier will work OK. A quad core processor will greatly improve performance
due to threading. A recent version of Raspbian Jessie operating system is recommended.
    
IMPORTANT - Review settings in config.py file and edit variables with nano as required.
You will need to perform a calibration to set the correct value for IMAGE_VIEW_FT 
variable based on the distance from camera to objects being measured for speed.  
See video and this Readme.md below for more details.   

### Quick Install   
Easy Install of speed-cam onto a Raspberry Pi Computer with latest Raspbian. 

    curl -L https://raw.github.com/pageauc/rpi-speed-camera/master/speed-install.sh | bash

From a computer logged into the RPI via ssh(Putty) session use mouse to highlight command above, right click, copy.  
Then select ssh(Putty) window, mouse right click, paste.  The command should 
download and execute the github speed-install.sh script for rpi-speed-camera object(vehicle) speed tracker.  
This install can also be done directly on an Internet connected Raspberry Pi via a console or desktop terminal session and web browser.      
Note - a raspbian apt-get update and upgrade will be performed as part of install 
so it may take some time if these are not up-to-date

#### or Manual Install   
From logged in RPI SSH session or console terminal perform the following.

    wget https://raw.github.com/pageauc/rpi-speed-camera/master/speed-install.sh
    chmod +x speed-install.sh
    ./speed-install.sh
    cd rpi-speed-camera
    ./speed-cam.py
    
or menubox.sh

    cd ~/rpi-speed-camera
    ./menubox.sh

