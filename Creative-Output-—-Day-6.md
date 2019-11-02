**November 2, 2019**

Last night, as I was looking online for what others have been using sliders for, someone who [used a slider to control the scale of an image](https://www.ioscreator.com/tutorials/swiftui-scale-image-tutorial) caught me eyes: from what I have learned yesterday, isn’t that not allowed in SwiftUI?

Today, I went back to Xcode and surprisingly found out that if I comment out some lines of code that throw me errors, it is actually plausible to achieve some similar effects.

![Control Corner Radius with Slider](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%206/Control%20Corner%20Radius%20with%20Slider.png)

I have successfully used the slider that controls the IP rating to also control the corner radius of another image, and it worked pretty well.

Afterwards, I uncommented these lines that I have just commented out, expecting that Xcode would once again throw me errors.

But what’s even more surprising this time was that, after waiting in front of my laptop and starring into the screen for a few minutes, I didn’t see any errors that pop up!

I tried adding back the padding adjusting and font size changing effects I once intended to add yesterday, but for some reason, it didn’t work out this time.

I have commented out almost every lines of important code, but Xcode still keeps throwing me errors.

![Commenting out Almost Everything](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%206/Commenting%20out%20Almost%20Everything.png)

What always drives me crazy about programming is that, I often don’t know why something doesn’t work, and when it actually starts working, I also don’t know why it works.

For most of the times, it is my problem for not thinking things thoroughly, but this time, I’m more than certain that SwiftUI is to blame.

I don’t know whether to laugh or to cry, realizing that deleting and adding back the exact lines of code can actually solve errors in SwiftUI.

It’s really like the joke of the year in the tech realm.

After complaining for a while, I sat back on my seat and tried adding a toggle to show and hide the long paragraph in my app.

Comparing to the `Stepper` and `Slider` elements I worked with yesterday, `Toggle` is a more straightforward element.

I have pretty much figured out that I would still have to call my variable with a `$` prefix, and it was quite easy to implement the idea after that.

![Hiding Paragraph with Toggle](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%206/Hiding%20Paragraph%20with%20Toggle.png)

All I needed to do was to wrap the `Text` element in a `if` statement, which tells the program to only display the paragraph when the toggle is switched on.

It all went pretty well until later today, when another weird issue started to bother me.

The live previews in Xcode are still functioning properly, but I wasn’t able to export my project onto my phone.

![Code Signing Issue](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%206/Code%20Signing%20Issue.png)

I was able to do so a few days ago, but this time, some code signing problems have occurred.

This actually wasn’t the only thing that went wrong.

Another pop-up window that asked me to type in my user name and password kept showing up, and it would always reappear after I have typed in the right credentials.

After some research online, I’m more than certain that the two weird issues are all related to the `keychain` in macOS.

I tried to restart my machine and resetting the `keychain` multiple times, but the same problem still persists.

I was thinking about erasing my hard drive and reinstalling macOS on it with my previous backups, but it would just waste me too much time and I don’t even know if it would fix the problem.

Finally I have decided to ignore these issues for the time being and fix them later in the week when I have enough time available.

For tomorrow, I will try to figure out why the things I wasn’t able to do yesterday (using variables as parameters for modifiers) could be done today, and what’s causing the issue.

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%206/ContentView.swift).