**October 29, 2019**

Today is the second day.

After I got up in the morning, I fired up Xcode, and created a new Single View App project.

![Creating New Project](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%202/Creating%20New%20Project.png)

I’m thinking about adding a few lines of text first, and then try out how to layout the texts if time permits.

Since Apple just announced the AirPods Pro yesterday, I quickly decided to make it the theme for today.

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

![Working Paragraph](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%202/Working%20Paragraph.png)

I again looked up on the [tutorial](https://developer.apple.com/tutorials/swiftui/creating-and-combining-views#combine-views-using-stacks) and found out that a `.padding()` call would be what I need.

I then added another `Text` element showing the price, played around with setting custom colors using RGB values and laying out different `Text` elements using an `HStack` stacked inside a `VStack`, and used a `Spacer()` call to further specify how I want the layout to be.

I also found out by accident that I can put an argument inside the `.padding()` call to make the spaces occur only on some specific sides.

![Paddings and Spacers](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%202/Paddings%20and%20Spacers.png)

For tomorrow, I plan to start working with importing and displaying images, and also try out what built-in effects SwiftUI have for modifying images.

I have also uploaded the [code](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%202/ContentView.swift) that I have worked on today. Feel free to check it out!