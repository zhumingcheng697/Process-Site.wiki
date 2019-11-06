**November 5, 2019**

Today is my second day working on my “courses” app.

The first thing I did was to try adding a background color to my `CourseView`.

I knew that the modifier for texts colors are `.foregroundColor()`—which I have been using since [day two](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-2)—but it wasn’t quite easy for me to find the modifier for background colors.

There is a `.background()` modifier, but the parameter required in the parentheses is a `View`, not a `Color` or an `Image`. 

I looked up online and surprisingly found out that I _can_ put a `Color` inside the parentheses.

![Adding Bg Color](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%209/Adding%20Bg%20Color.png)

I added a blue background color for testing, and immediately something problematic showed up: the padding isn’t working.

Because the `.background()` modifier was called _before_ the `.padding()` modifier, the program was drawing the blue background first and then adding an empty padding around it, which caused the problem.

I rearranged the order of the two modifiers to make the padding colored, added a third `.cornerRadius()` modifier to make the frames look more like cards, and changed the color of the text to create a higher contrast.

I also changed the background color from blue to orange, since the blue looked really ugly to me.

![Adjusted Bg](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%209/Adjusted%20Bg.png)

And the next thing I did was to spread out each card evenly on the screen, creating only a slim space on the vertical sides of the screen.

I first tried to use a `.frame()` modifier, which constrains each card to a hard-coded size, say, 400px by 300px.

The thing that would break the `.frame()` command is that, different devices have different screen sizes, and having hard-coded values would make the cards appear at the exact same size on different screens. One value may be ideal for a smaller phone, say, an iPhone 5s, but that would be way too tiny for an 12.9" iPad Pro.

Then, I decided to embed the original `VStack` inside an `HStack`, and add two `Spacer()` around the `VStack` to stretch the view out.

I also had to added some additional padding after the original `.background()` and `.cornerRadius()` modifiers, so that the cards won’t stretch too far into the sides.

![Bg with Proper Padding](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%209/Bg%20with%20Proper%20Padding.png)

Another thing I wanted to do was to change the color of each cards separately.

To do so, I added an `bgColor` attribute to the `Course` `Class`, and changed the initializer accordingly.

For the default color of a card, I decided to use the _NYU Violet_, which is very elegant in my opinion.

In Swift, there isn’t a way to create a new color using the HEX values—like `#57068C`—and what I have always done before was to convert the easier-to-memorize HEX value to the 8-bit RGB values—like `87, 6, 140`—and used these values to initialize a color.

But this time, since I am working in a real Xcode project, not the Swift Playground I’ve been playing around with, I tried to create a custom color in the Assets folder.

![Custom Color](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%209/Custom%20Color.png) 

Although I had used the Assets folder when importing images on [day three](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-3), I actually wasn’t quite familiar with how it works except for the fact that it handles drag-and-drop quite well.

To add a custom color, I tried tapping two fingers on the trackpad, and on the menu was an option to create a “New Color Set.”

I selected it, and the system showed me this detailed window for manipulating colors.

Besides some basic options like specifying the color and the color gamut (standard sRGB or the wide-color Display P3), there are even options to change the color for dark mode and high contrast mode, but I think that wouldn’t be necessary for now so I just left it that way.

![Colorful Bg](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%209/Colorful%20Bg.png)

After that, I added the `bgColor: ` argument to some of the `Course` elements inside the array, and left others blank so that they can use the default color.

Once the code has been reloaded, it actually looked very nice.

I intentionally tried to make it look like a rainbow, because I’ve realized that using random colors would make the screen very unharmonious and, well, ugly.

For tomorrow, I plan to add a button that can add a new course to the list, and maybe find some way to edit the detail of each course if I get enough time.

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%209/ContentView.swift).