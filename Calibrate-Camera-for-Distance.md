### Calibration Procedure   
speed-cam.py needs to be calibrated in order to display a correct speed.

To Calibrate IMAGE_VIEW_FT variable perform the following

* Setup the RPI camera to point to the view to be monitored.
* Login to RPI using SSH or desktop terminal session and cd to rpi-speed-camera folder
* Use nano to edit config.py. Edit variable calibrate=True  ctl-x y to save
* Start speed-cam.py eg python ./speed-cam.py
* Motion will automatically be detected and calibration images will be
  put in images folder with prefix calib-
* Monitor progress and calibration images. Press ctrl-c to Quit when done. 
* Adjust the y_upper and y_lower variables to cover the road area.  Note
  image 0,0 is the top left hand corner and values are in pixels.  Do not
  exceed the CAMERA_HEIGHT default 240 value  
* Open calibration images with an image viewer program and use hash marks to
  record pixels for vehicle length
  Note each division is 10 pixels.  I use filezilla to transfer files to/from
  my PC and the RPI using sftp protocol and the RPI IP address.
* Use formula below to calculate a value for IMAGE_VIEW_FT variable   
  You should use several photos to confirm and average results.
* Use nano to edit the config.py and change IMAGE_VIEW_FT variable value
  to new calculated value.  Also change variable calibrate = False
* Restart speed_cam.py and monitor console messages.
  Perform a test using a vehicle at a known speed to verify calibration.
* Make sure y_upper and y_lower variables are correctly set for the area to
  monitor. This will restrict motion detection to area between these variable
  values.  Make sure top of vehicles is included.
  
Please note that if road is too close and/or vehicles are moving too quickly then
the camera may not capture motion and/or record vehicle in speed photo.
  
### Calibration Formula  
Use this formula to calculate a value for IMAGE_VIEW_FT
 
IMAGE_VIEW_FT = (CAMERA_WIDTH * Ref_Obj_ft) / num_px_for_Ref_Object

eg (320 * 18) / 80 = 72
  
### Configuration Settings  
Variable values are stored in the config.py file and are imported
when speed-cam.py is run.  Use the nano editor to modify these settings
per the comments.  Most settings should be OK and should not need to be
changed. Others may need to be fine tuned.  The openCV settings most
likely won't need to be changed unless you are familiar with them.

Note if log_data_to_file is set it will save tracking data to a .csv file
in the same folder as speed-cam.py  eg speed-cam.csv 
