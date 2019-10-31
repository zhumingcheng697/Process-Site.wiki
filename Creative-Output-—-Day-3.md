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

Just to be sure, I switched the testing device back to an iPad, and it actually worked better than I expected. The  automatic layout is really working!

![Corrected Layout](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%203/Corrected%20Layout.png)

I then used the other images I imported earlier, added a shadow effect on the PNG with an alpha layer, and masked out a long JPEG using a circle.

The shadow looked really great with it being around the outline of the AirPods case—thanks to how PNG images work—and the circle also looked fine to me.

Everything was all working perfectly until I switched the testing device back to an iPhone: the long paragraph that I worked on yesterday got cropped off!

Instead of showing the whole paragraph—like it did before—it only shows a few lines of the text now. The rest of the text is gone and there is just some ellipsis at the end of the last line to indicate that some part of the paragraph has been omitted.

![Cropped Paragraph](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%203/Cropped%20Paragraph.png)

With no one to turn to—yes, the [tutorial](https://developer.apple.com/tutorials/swiftui/creating-and-combining-views#combine-views-using-stacks) doesn’t cover that, and yes, SwiftUI is quite a new thing so no answer on Google—I began playing with other modifiers again.

After a while, I think I have found what I needed—`.lineLimit()`.

By using this call, I can explicitly declare how many number of lines I want the program to display at maximum. I tried to use an arbitrary number like 20 first, but then realized it is possible that I have more than 20 lines of text to display. Finally I decided on using `Int.max`—the maximum number an `Int` value can store—which is at least a few hundred trillion.

This call would work, but it just doesn’t feel right. It seemed like an _ugly_ hack to me.

But since I still haven’t figure out the _elegant_ way by now, I will just keep it that way.

It’s the downside for too much automation, I guess.

![Order Matters](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%203/Order%20Matters.png)

I also added a few other effect, like adjusting image brightness, blurring out the image, and rounding image corners, just to have a better idea of how these effects work.

I have accidentally found out that the sequence of each modifier matters a lot. Notice how applying the blurring and the corner rounding in two different orders would result in edges of drastically different looks.

For tomorrow, I plan to start working with either some basic animations and interactions, or storing and accessing data.

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%203/ContentView.swift).

Also, I have realized that the Apple [tutorial](https://developer.apple.com/tutorials/swiftui/creating-and-combining-views#combine-views-using-stacks) may not be exactly what I need, and I have decide to look up some other sources (mainly videos) on the Internet as well.