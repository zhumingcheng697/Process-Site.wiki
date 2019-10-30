**October 30, 2019**

And here comes the third day!

As I planned yesterday, I am going to start working with images today.

I went to Apple’s website and downloaded a few images on the [AirPods Pro](https://www.apple.com/airpods-pro/) page. Some are traditional JPEGs, some are PNGs with an alpha layer.

To begin using these images in my program, I first needed to import these images into the Assets folder of my project. I also renamed these images so that it would be much easier to access them later on.

![Importing Images](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%203/Importing%20Images.png)

I really like how the designers at Apple let a simple “drag and drop” does all the importing job in Xcode, and I didn’t need to open any drop-down menu or select the files in a new pop-up window. It just feels so natural and pleasing.

And then, I need to let the images appear on the screen.

After I added a simple `Image()` call, the image I wanted did show up on the screen, but not in the way I wanted—I took up almost the entire screen!

![Image Taking up Entire Screen](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%203/Image%20Taking%20up%20Entire%20Screen.png)

I played around with the modifiers and found one called `.resizable()`. It did make the image take up less space on the screen, but it did so by stretching the image and completed distorted the aspect ratio of the image.

I tried to use another modifier called `.aspectRatio()`, but it required me to explicitly specify the aspect ratio I want the image to display in, and it just didn’t seem to be the modifier I needed.

Because the [tutorial](https://developer.apple.com/tutorials/swiftui/creating-and-combining-views#combine-views-using-stacks) was quite simple and did’t cover how to resize an image while maintaining its original aspect ratio, I had to keep trying on my own in Xcode.

Luckily, I found two modifier called `.scaledToFill()` and `.scaledToFit()` in the menu, and the second one turned out to be exactly what I needed. 

![Scale to Fit](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%203/Scale%20to%20Fit.png)

One thing I noticed was that there were some empty space on the sides of the image, and I wanted them gone.

I looked into the code and realized it was the `.padding()` call I used yesterday that was causing the problem. The `.padding()` call affects everything inside the `VStack`—which includes the image—and I would have to somehow disable it for the image.

I tried moving the `.padding()` call from the end of the `VStack` to the end of each element, and it worked. There are now weird padding on the left and right sizes now!

Just to be sure, I switched the testing device back to an iPad, and it actually worked better than I expected! The  automatic lay out was amazing. Seriously.

![Corrected Layout](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%203/Corrected%20Layout.png)
