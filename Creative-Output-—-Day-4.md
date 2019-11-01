**October 31, 2019**

This morning, because the Mac App Store has been somehow unaccessible through NYU Wi‑Fi since the first day I got here, I went to the Apple’s developer website and downloaded the latest Xcode release through my browser.

Many people would recommend not updating these technical stuff too often—which I would also recommend others especially when it comes to programming and iOS app development, as Apple has been notorious for changing their API every a few weeks—but my iPhone on iOS 13.2 is no longer supported by the old Xcode 11.0 that I have been using, so I had no choice but to update.

Anyway, after I updated to Xcode 11.2, I have realized that the screen layout has changed once again without me changing any lines of code.

![Changed Layout after Update](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%204/Changed%20Layout%20after%20Update.png)

After a closer look, I have noticed that it wasn’t just the layout that has changed.

The font size for the texts has changed, and the paragraph also got cropped off again.

Everything just happened overnight without me changing any code.

I added some padding around the huge image on the top, but the overall layout and the paragraph still remained the same.

I then tried to group the paragraph and the last two images into a `ScrollView`, which is, like the name suggests, a scrollable view, and it finally starts working.

I tested it out in a live preview, and when I dragged the screen on the preview device, the scrolling actually worked.

![Scroll View](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%204/Scroll%20View.png)

I then started what I was supposed to start working on since the very beginning this morning: animation.

The first step was to declare a variable with a `@State` tag to describe what state the elements are.

I didn’t really know why there has to be such a tag, but the program always throws me an error if I don’t include the tag, so I just added it anyway.

At first, I wanted to recreate something like the “3D Touch” effect with animation: the image would change in some way when the user press on the screen, and change back to its original style when the user releases his/her finger.

I have found a modifier called `.onLongPressGesture()`, and I think that this would be a nice way to find out if a long press has been registered (since 3D Touch has been officially depreciated by Apple and there wasn’t an API that relates to 3D Touch in SwiftUI).

I added a few effects on the image—including rotation and scaling—that depends on the `@State` variable I have just created.

After adding the `.animation()` modifier that handles the animation automatically, I tested the design out in the live preview.

![One-Way Animation](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%204/One-Way%20Animation.png)

It worked quite well registering the long press and doing the first part of the animation, but returning to the initial state just wasn’t happening.

I immediately realized that I might need to make the `@State` variable return to its original value after the press, but I didn’t know how to do so.

After a while, I decided to do a much simpler animation: press once to rotate and scale, press again to get back to the original shape.

I slightly changed a few lines of code and it starts to animate back and forth as I press on the image now.

I also added some similar animations to the other two images, and it worked out pretty well.

![Multiple Reversible Animations](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%204/Multiple%20Reversible%20Animations.png)

Through these trials, I found out that SwiftUI would automatically adjust the spacing between different elements in real time if any of the two elements become too close to or too far from each other, and this adjustment can also be animated with a simple `.animation()` call.

This is a really useful feature to have, especially once the UI elements get more and more complicated, programming their individual behavior one by one would be almost impossible.

At last, I switch the testing device to an iPad in order to check out the compatibility of the code on screens of different sizes.

![Animation on Big Screen](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%204/Animation%20on%20Big%20Screen.png)

Just as I expected, the animations and layout also worked quite well on the big screen, thanks to the SwiftUI’s intelligent real-time adjustments.

For tomorrow, I will try to work on some more advanced interactions, maybe build a few buttons.

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%204/ContentView.swift).