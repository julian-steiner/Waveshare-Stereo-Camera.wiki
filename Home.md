# Waveshare-Stereo-Camera wiki!
## Connecting to the camera
To connect to the camera just create a camera object, this will automatically try to connect to the camera at the given ports

    #include <StereoCamera.h>
    waveshare::StereoCamera camera(2, 4);

## Reading single images from the camera
The images are stored in StereoImage objects which have functions for showing them and saving them to files
The images are saved to the following two paths imageDir\right\ and imageDir\left\, these two folders have to be created in order for the program to save the images

    waveshare::StereoImage image;
    image = camera.read();

    // Showing an image
    image.show("Image1");

    // Saving an image
    img.saveToFile("images/", "testImage.png");