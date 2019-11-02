**November 2, 2019**

Last night, as I was looking online for what others have been using sliders for, someone who [used a slider to control the scale of an image](https://www.ioscreator.com/tutorials/swiftui-scale-image-tutorial) caught me eyes: from what I have learned yesterday, isn’t that not allowed in SwiftUI?

Today, I went back to Xcode and surprisingly found out that if I comment out some lines of code that throw me errors, it is actually plausible to achieve some similar effects.

![Control Corner Radius with Slider](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%206/Control%20Corner%20Radius%20with%20Slider.png)

I have successfully used the slider that controls the IP rating to also control the corner radius of another image, and it worked pretty well.

Afterwards, I uncommented these lines that I have just commented out, expecting that Xcode would once again throw me errors.

What’s even more surprising this time was that, after waiting in front of my laptop and starring into the screen for a long time, I didn’t see any errors that pop up!

I tried adding back the padding adjusting and font size changing effects I once intended to add yesterday, but for some reason, it didn’t work out this time.

I have commented out almost every lines of important code, but Xcode still keeps throwing me errors.

![Commenting out Almost Everything](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%206/Commenting%20out%20Almost%20Everything.png)

What always drives me crazy about programming is that, I often don’t know why something doesn’t work, and when it actually starts working, I also don’t know why it works.

For most of the times, it is my problem for not thinking things through, but this time, I’m more than certain that SwiftUI is to blame.

I don’t know whether to laugh or to cry, realizing that deleting and adding back the exact lines of code can actually solve errors in SwiftUI.

After complaining for a while, I sat back on my seat and tried adding a toggle to show and hide the long paragraph in my app.

Comparing to the `Stepper` and `Slider` elements I worked with yesterday, `Toggle` is a more straightforward element.

I have pretty much figured out that I would still have to call my variable with a `$` prefix, and it was quite easy to implement the idea after that.

![Hiding Paragraph with Toggle](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%206/Hiding%20Paragraph%20with%20Toggle.png)

All I needed to do was to wrap the `Text` element in a `if` statement, which tells the program to only display the paragraph when the toggle is switched on.
