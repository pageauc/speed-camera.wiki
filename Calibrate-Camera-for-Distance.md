### Calibration Procedure   
speed-cam.py needs to be calibrated in order to display a correct speed.

To Calibrate IMAGE_VIEW_FT variable perform the following

* Setup the RPI camera to point to the view to be monitored.
* Login to RPI using SSH or desktop terminal session and cd to rpi-speed-camera folder
* Run ./menubox.sh or nano config.py and Edit variable calibrate=True  ctl-x y to save
* Adjust the y_upper, y_lower, x_left and x_right variables to cover the motion monitor area.  Note
  image 0,0 is the top left hand corner and values are in pixels.  Do not
  exceed the CAMERA_HEIGHT default image size width, height values.  Make sure track_length will fit between x_left and   x_right 
* Start speed-cam.py eg python ./speed-cam.py using menubox.sh or from command line
* Motion will automatically be detected and calibration images will be
  saved in images folder with prefix calib-
* Use menubox.sh to run makehtml.py periodically, ensure webserver is running then view calibration images from web browser.
* Monitor progress by checking the speed-cam.csv file and calibration images in images folder. Press ctrl-c to Quit speed-cam.py when done. 
* Open calibration images with an image viewer program or using a web browser. Use hash marks to
  record pixels for vehicle length. Note each division is 10 pixels.  I use filezilla to transfer files to/from
  my PC and the RPI using sftp protocol and the RPI IP address.
* Use formula below to calculate a value for IMAGE_VIEW_FT variable   
  You should use several photos to confirm and average results. You will need to know the actual lengths of vehicles in the calibration images for use in the formula below.  This will normally be between 13 and 21 feet for cars and/or light trucks.
* Use nano to edit the config.py and change IMAGE_VIEW_FT variable value
  to new calculated value.  Also change variable calibrate = False
* Restart speed_cam.py and monitor console messages.
  Perform a test using a vehicle at a known speed to verify calibration.
* Make sure y_upper, y_lower, x_left and x_right variables are correctly set for the area to monitor per the calibration images or opencv desktop window. This will restrict motion detection to area within these variable values.  Make sure top of object/vehicle(s) is included.
  
Please note that if road/distance to motion is too close and/or moving too quickly then
the camera may not capture motion and/or record speed on photo.
  
### Calibration Formula  
Use this formula to calculate a value for IMAGE_VIEW_FT
***NOTE*** Ref_Obj_ft is the actual length in feet of the vehicle in calibration image(s)
 
IMAGE_VIEW_FT = (CAMERA_WIDTH * Ref_Obj_ft) / num_px_for_Ref_Object

Eg 
This would be for an 18 ft vehicle with 80 px hatch marks and 1280 px image width   
(320 * 18) / 80 = 72 

This would be for an 18 ft vehicle with 320 px hatch marks and 1280 px image width   
(1280 * 18) / 320 = 72  

[How to View Speed Data](https://github.com/pageauc/rpi-speed-camera/wiki/How-to-View-Data)   

