Welcome to the rpi-speed-camera wiki!

# speed-cam.py an Object Speed Tracker    
#### A Raspberry Pi, Unix, Windows Speed Camera using python, pi-camera, openCV, Video Stream

### Program Description   
This is windows, unix and raspberry pi computer and openCV object motion speed tracker program.
It is written in python and bash script and uses openCV to detect and track object motion and speed.
This can be used for vehicles or any other moving objects.  It tracks the speed of
the largest moving object in the camera view. This program has been tested and runs
using python2 or python3 and associated opencv 2 or 3 version.  For non Raspberry Pi computers you will need a USB web camera installed.  

***Note*** opencv3 requires install from source.  I have a whiptail menu driven script to automate download, dependencies install, cmake and compile of opencv3, if you are interested see my GitHub project [Raspberry Pi Menu Driven OpenCV 3.2.0 Compile from Source Script](https://github.com/pageauc/opencv3-setup).

This project also includes a [menu driven admin tool](https://github.com/pageauc/rpi-speed-camera/wiki/Admin-and-Settings)  called menubox.sh that can perform most speed camera operations

### Operation
The program will detect motion in the [field of view](http://picamera.readthedocs.io/en/release-1.12/fov.html) and use opencv to calculate
the largest contour and return its x,y coordinate.  Motion is tracked for a specified
pixel length and speed reported.  Motion detection is
restricted between y_upper, y_lower, x_left, x_right variables (rectangle area of road or area of interest).
***Only motion within this rectangle is tracked.***
If a track is longer than track_len_trig variable then average speed will be 
calculated (based on cal_obj_px and cal_obj_mm variables) and a speed photo will be
taken and saved in an images folder. If config.py variable log_data_to_file=True then a
speed-cam.csv file will be created/updated with event data stored in
CSV (Comma Separated Values) format. This can be imported into a spreadsheet.

The results are recorded on speed photos and optionally in a CSV data file that can be
imported to a spreadsheet or other program for additional processing.  The CSV data 
can also be used to create web pages that can be [viewed on a web browser](https://github.com/pageauc/rpi-speed-camera/wiki/How-to-View-Data) from another computer on the same network.  

[How to Install rpi-speed-camera](https://github.com/pageauc/rpi-speed-camera/wiki/Prerequisites-and-Install) 

### Links  

* YouTube Speed Camera Demo Video https://youtu.be/eRi50BbJUro
* YouTube Speed Lapse Video - A Day on the Street https://youtu.be/-xdB_x_CbC8 
* Speed Camera RPI Forum post https://www.raspberrypi.org/forums/viewtopic.php?p=1004150#p1004150
* YouTube motion-track video https://youtu.be/09JS7twPBsQ
* YouTube Channel https://www.youtube.com/user/pageaucp 
* Speed Camera GitHub Repo https://github.com/pageauc/rpi-speed-camera    
