## Calibration Procedure   
speed-cam.py needs to be calibrated in order to display a better speed result.
  
***IMPORTANT:*** If you are using a plugin then the calibration settings will be in each plugin file.  Make sure you change the plugin setting rather than the config.py settings.   

Measure vehicle/object using a tape measure or reference make and model lengths here http://www.automobiledimension.com/

To Calibrate cal_obj_px and cal_obj_mm variables perform the following

* Login to RPI using SSH or desktop terminal session and [cd to speed-camera folder and run menubox.sh](https://github.com/pageauc/speed-camera/wiki/How-to-Run#admin-with-menuboxsh)
* Use [menubox.sh](https://github.com/pageauc/speed-camera/wiki/How-to-Run#admin-with-menuboxsh) to run webserver and speed-cam.py as background tasks. 
* Access [webserver images from a browser](https://github.com/pageauc/speed-camera/wiki/How-to-View-Data#how-to-view-images-and-or-data-from-a-web-browser) and adjust seed camera to point to the view to be monitored.
* Run ***./menubox.sh*** or ***nano config.py*** and edit [config.py](https://github.com/pageauc/speed-camera/blob/master/config.py) variable ***calibrate=True***
* if required Adjust the y_upper and y_lower variables to cover the road area. Note image 0,0 is the top left hand corner and values are in pixels. Do not exceed the CAMERA_HEIGHT value
* In nano save changes ( ctl-x y to save )
* Use menubox.sh to stop the restart speed-cam.py so new settings will take effect.
* Motion will automatically be detected and calibration images will be put in images folder with prefix calib-
* Monitor progress and calibration images. Press ctrl-c to Quit when done.
* View calibration images with image viewer program or via webserver and use hash marks to record cal_obj_px for vehicle/object length Note each division is 10 pixels. I use filezilla to transfer files to/from my PC and the RPI using sftp protocol and the RPI IP address.
* Record cal_obj_mm length of the speed object above in millimeters
* You should use several photos to confirm and average results.
* Use nano to edit the config.py and change values for variables cal_obj_px and cal_obj_mm to new values. Also change variable calibrate = False
* Exit nano then start speed_cam.py and monitor console messages. Perform a test using a vehicle at a known speed to verify calibration.
* Make sure y_upper and y_lower variables are correctly set for the area to monitor zone. This will restrict motion detection to area between these variable values. Make sure top of vehicles/objects is included.

Please note that if road is too close and/or vehicles are moving too quickly then the camera may not capture motion and/or record vehicle in speed photo.

[How to View Speed Data](https://github.com/pageauc/rpi-speed-camera/wiki/How-to-View-Data)   

