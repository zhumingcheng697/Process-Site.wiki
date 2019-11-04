**November 4, 2019**

This morning, I once again spent a couple of hours trying to figure out the `keychain` issue that has been keeping me from loading my app onto my iPhone and iPad.

I reset my Xcode account, rebooted my laptop multiple times, and ran a couple of lines of code in the terminal, but the problem still persisted.

Right before I headed out for lunch, I opened a new Xcode project.

I have decided to create an app that lists all the courses that I am going to take in the next semester.

![Creating Layout](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%208/Creating%20Layout.png)

After lunch, I started to add and layout text boxes—what I have been doing since [day two](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-2).

Once I have understood how the `VStack` and `HStack` work within each other, this step wasn’t quite complicated.

One thing I haven’t tried before was to adjust the alignment of the elements inside a `VStack` or `HStack` by adding a simple `alignment:` argument.

Another thing that annoyed me for a while was how to adjust the scale of an SF Symbol.

SF Symbols are a set of universal glyphs Apple introduced at WWDC 2019 with SwiftUI, and can be handled more like texts and less like images.

![SF Symbols](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%208/SF%20Symbols.png)

I have actually tried out SF Symbols [yesterday](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-7) when creating the context menu, but I didn’t go too deep into it. I just added two symbols using the `Image(systemName: )` initializer and haven’t add a single modifier.

Today, I first used a `.imageScale()` modifier to adjust the size of the glyph, but the scale to which it can be modified was quite limited. There were just three options: `.large`, `.middle`, and `.small`.

I tried using the `.scale()` modifier, but it scaled up the glyph like a bitmap, and blurred the glyph out.

I then looked up online and someone mentioned that SF Symbols can also be adjusted with some modifiers used for texts.

I tried using `.font()` to adjust the size of the glyph, and it actually worked.

![Course Class](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%208/Course%20Class.png)

The next thing I did was to built a `Class` to store all the information related to each course: the course name, course code, and the date, time, and place the class meets, etc.

I added a default value for the glyph, as some courses may or may not have a very relevant SF Symbol available; and I also added a placeholder for the place where the class meets, so that neither I nor the user would have to  type out “TBA,” “N/A” or even “I don’t know” by hand when initializing a new `Course` later on.

After creating the `Course` `Class`, I put all the previous information I typed in the `View` into a new `Course` variable, and tested if it would work like intended.

It did.

![ForEach](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%208/ForEach.png)

I then created an array consisting two different courses, and tried to display them using a `for` loop.

Unfortunately, the traditional `for ... in` Swift syntax doesn’t work here.

I knew that there is a `ForEach()` syntax in SwiftUI, but didn’t know what are the arguments and parameters `ForEach()` require, or that `for ... in` is actually completely incompatible with views.

After some research online, I was able to get the code working.

![Scroll List](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%208/Scroll%20List.png)

Afterwards, I put all the courses I plan to take next semester into the array, and put the `ForEach()` statement inside a `ScrollView`, so that the user can scroll for more information if it doesn’t fit into one screen.

To make the code simpler, I also extracted the `View` inside the `ForEach()` loop into a subview.

All I needed to do was to tap on the “Extract Subview” function in Xcode and manage the data handling manually (basically tell the program which course to display).

I also noticed that the `VStack` that wrapped around the `ScrollView` is no longer needed after I added the `ScrollView`, so I just deleted it for the sake of simplicity.

![Extracted Subview](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%208/Extracted%20Subview.png)

For tomorrow, I plan to put the courses information I worked on today inside some colorful “cards” and probably design an edit screen that lets the user edit the courses information, if time permits. 

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%208/ContentView.swift).