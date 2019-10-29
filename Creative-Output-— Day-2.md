**October 29, 2019**

Today is the second day.

After I got up in the morning, I fired up Xcode, and created a new Single View App project.

![Creating New Project](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%202/Creating%20New%20Project.png)

I’m thinking about adding a few lines of text first, and maybe add an image if time permits.

Since Apple just announced the AirPods Pro yesterday, I quickly decided to make an app about it.

I created a heading that says “AirPods Pro,” added a few adjustments to it, like the font size, font weight, and font color. 

I quickly realized that the SwiftUI syntax is actually quite straightforward: all I needed to do was to declare what I want to display in the `body` of a `View`, specify how I want to display it, and the program is automatically doing the rest of the alignment and layout for me. 

![Creating the Heading](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%202/Creating%20the%20Heading.png)

In these few lines of code, for instance, I didn’t specify where I want the text to be, but the program has smartly placed it to the center of the screen, instead of some weird places like one of the corners of the screen. 

I then wanted to add a paragraph of text, just to try out how the program would respond.

At first, I stepped into an error when I tried to add a second `Text` element. I looked up on the [tutorial](https://developer.apple.com/tutorials/swiftui/creating-and-combining-views#combine-views-using-stacks) and I realized that I have to embed the two `Text` elements into either a `VStack` or an `HStack`, which groups the text and tells the program whether to layout the texts vertically or horizontally.

![Error for Missing Stack](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%202/Error%20for%20Missing%20Stack.png)

After placing the heading and the paragraph in a `VStack`, the program now runs smoothly.

I also switched the testing screen size from an iPhone to an iPad, and amazingly the heading and the paragraph are still perfectly in the center of the screen, regardless of the screen size!

The only problem now is that the paragraph spreads out too far on the screen, leaving almost no room on the two sides and making the screen looks too compact.

I again looked up on the [tutorial](https://developer.apple.com/tutorials/swiftui/creating-and-combining-views#combine-views-using-stacks), I found out that a `.padding()`

