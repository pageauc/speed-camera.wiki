## Requirements
### Windows and Non RPI Unix Distro's
Requires a Windows, Unix platform with a [**USB Web Camera**](https://www.amazon.com/gp/product/B000VTQ3LU/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1) This Sony Playstation Eye is my recommendation This works out of the box on RPI On windows install drivers from here https://github.com/cboulay/PSMoveService/wiki/PSEye-Software-Setup-(Windows). This is an inexpensive cam with high fps and quality but other USB web cameras will work Ok as well. 

### Raspberry Pi Computer
A Raspberry Pi computer with a **RPI camera module** or **web camera installed**, configured and tested to verify it is working. I used a RPI model 3, B2 but a B+ or earlier will work OK. If you experience slow performance with a single core computer try replacing config.py with config.py.240 file per commands below

    cd ~/speed-camera
    cp config.py.240 config.py

A quad core processor will greatly improve performance and uses default 720 settings. Due to threading, a recent version of Raspbian Jessie operating system is recommended.  Speed-cam.py has been tested and runs using python3 and opencv3
    
***IMPORTANT*** - Review settings in config.py file and edit variables with nano or menubox.sh Settings menu as required.
You will need to perform a [calibration](https://github.com/pageauc/rpi-speed-camera/wiki/Calibrate-Camera-for-Distance) to set the correct value for IMAGE_VIEW_FT variable based on the distance from camera to objects being measured for speed.  
See [YouTube Video](https://youtu.be/eRi50BbJUro) or [How to Calibrate](https://github.com/pageauc/rpi-speed-camera/wiki/Calibrate-Camera-for-Distance).  See [Wiki](https://github.com/pageauc/rpi-speed-camera/wiki) for more details. 

## Quick Install   
Easy Install of speed-cam onto a Raspberry Pi Computer with latest Raspbian or Debian. 

    curl -L https://raw.github.com/pageauc/rpi-speed-camera/master/speed-install.sh | bash

* From a computer logged into the RPI via ssh(Putty) session use mouse to highlight command above, right click, copy.  
* Then select ssh(Putty) window, mouse right click, paste.  

For Windows access the Speed Camera GitHub page here https://github.com/pageauc/rpi-speed-camera then select the Download button in the top right of the web page.  You can either clone or download a zip file.  For a not RPI unix platform like Debian the bash curl script install should work.

The command should download and execute the github [speed-install.sh](https://github.com/pageauc/rpi-speed-camera/blob/master/speed-install.sh) script for the speed camera object speed tracker. This install can also be done directly on an Internet connected Raspberry Pi via a console or desktop terminal session and web browser.      
***Note*** - a raspbian apt-get update and upgrade will be performed as part of install so it may take some time if these are not up-to-date

## Manual Install   
From logged in RPI SSH session or console terminal perform the following.

    wget https://raw.github.com/pageauc/rpi-speed-camera/master/speed-install.sh
    chmod +x speed-install.sh
    ./speed-install.sh
    cd speed-camera
    ./speed-cam.py
    
or menubox.sh

    cd ~/speed-camera
    ./menubox.sh

[How to Run](https://github.com/pageauc/rpi-speed-camera/wiki/How-to-Run) 

## Windows or Non RPI Unix Installs

For Windows or Unix computer platforms (non RPI or Debian) ensure you have the most up-to-date python version. For Downloads visit https://www.python.org/downloads

The latest python versions include numpy and recent opencv that is required to run this code. You will also need a USB web cam installed and working. To install this program access the GitHub project page at
https://raw.github.com/pageauc/cam-track
and select the green Clone or download zip option. the files will be cloned or zipped to a cam-track folder. You can run the code from console, gui desktop or from python IDLE application.