# Overview
The motion detection technique utilized in this project relays on Raspberry Pi camera module and a python script with OpenCV library. The only prerequisites to launching it are the installation of the aforementioned library and properly connecting the camera to the Raspberry.

## Detection
Detection in the supplied script employs createBackgroundSubtractorMOG2 method of the OpenCV library. Per OpenCV docs "it is a Gaussian Mixture-based Background/Foreground Segmentation Algorithm". In short, it creates a background mask from the first available frame of the video feed, then uses it to spot the differences in the current frame. One important feature of this algorithm is that it selects the appropriate number of Gaussian distribution for each pixel, rendering it much less susceptible to illumination changes.

## The main loop
The main element of the added script is the loop that cleans the video feed, detects movement and creates a screen capture if one is detected. First, the previously created background mask is used on the frame to extract differences and the cleaning process is done. The morphological operations used to up the quality of the detection are simple closing and blurring operations, ensuring little to none noise in the image. Next, binarization is done with a proper threshold to exclude any shadows (if a pixel has a smaller value than 127 it is considered black, the rest is treated as white). Using findContours from the OpenCV library, the detected movement is highlighted by a green bounding box (if none is found, the loop moves on to the next frame). The program reads current GPS coordinates from the GPS/Lora shield, if there is no GPS fix at the moment it reads 0, 0. It sends a movement detection alert using the Lora UNIX socket, containing the location data. Then, the captured image with the frames is saved with the current date and time written into the filename. If the movement detection happened within 10 seconds from the start of the script or the last detected motion, then the alarm will not be made.

## The script
The script follows a simple algorithm:
* setup the camera
* create a background mask from the feed
* create the kernel (seed) for the morphological operations
* launch the loop

