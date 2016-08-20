# Machine learning + Image processing

Okay !

### What image processing is ?

According to the [Wikipedia](https://en.wikipedia.org/wiki/Image_processing)
> In imaging science, image processing is processing of images using mathematical operations by using any form of signal processing for which the input is an image, a series of images, or a video, such as a photograph or video frame; the output of image processing may be either an image or a set of characteristics or parameters related to the image.

### What color spaces are ?

> [Wikipedia](https://en.wikipedia.org/wiki/Color_space) A color space is a specific organization of colors. In combination with physical device profiling, it allows for reproducible representations of color, in both analog and digital representations.

### How machine can see our CAPTCHA characters ?

Now we know what color spaces are. So let me decide the HSV or HSL color spaces.

> [Wikipedia](https://en.wikipedia.org/wiki/HSL_and_HSV) HSL and HSV are the two most common cylindrical-coordinate representations of points in an RGB color model. The two representations rearrange the geometry of RGB in an attempt to be more intuitive and perceptually relevant than the cartesian (cube) representation. Developed in the 1970s for computer graphics applications, HSL and HSV are used today in color pickers, in image editing software, and less commonly in image analysis and computer vision.

I used HSV for my color space.

+ Hue : The "attribute of a visual sensation according to which an area appears to be similar to one of the perceived colors: red, yellow, green, and blue, or to a combination of two of them".
+ Saturation : The density of color.
+ Value : The brightness of color.

|RGB|HSV|
|---|---|
|<img src="https://i.imgsafe.org/424d337027.jpg" style="width:200px;height:50px;"/>|<img src="https://i.imgsafe.org/424d337027.jpg" style="width:200px;height:50px;"/>|

In the pictures according to table , you can see what is the different between HSV and RGB

In all image processing that I did , If I want to detect colors first of all , I changed the color space to HSV.

In HSV color space machine can detect colors very easily and we can tell computer to detect which colors , Dark red , Light red , Dark green , Light green , Thick blue , Haze blue and etc...

### Image processing library

> [Wikipedia](https://en.wikipedia.org/wiki/OpenCV) OpenCV (Open Source Computer Vision) is a library of programming functions mainly aimed at real-time computer vision, originally developed by Intel's research center in Nizhny Novgorod (Russia), later supported by Willow Garage and now maintained by Itseez .The library is cross-platform and free for use under the open-source BSD license.

You can see the source of opencv in [this](https://github.com/opencv/opencv) repo.

#### Let's going deeper in next page ...