**November 3, 2019**

Yesterday, I’ve been complaining a lot about how commenting out and uncommenting lines can solve errors in SwiftUI, but today, I may have understood what is actually causing this strange issue.

This morning, as I tried to redo what I wanted to yesterday and the day before—to control the padding of a text box using the value from a slider—Xcode, just like always, started to throw me random errors.

But after I commented out all the codes that were actually able to compile previously, one interesting error popped up: the program wanted me to wrap my slider value inside a `CGFloat` explicitly.

I checked the declaration of my slider value, and it turned out to be an `Int`.

Normally, the conversion between numeral variables (`Int`, `Double`, and something fancier like `CGFloat`) would happen automatically, but somehow the code just wouldn’t compile this time if I don’t convert it manually.

After I have dealt with this `CGFloat` conversion issue, everything started to work.

![Control Padding with Slider](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/Control%20Padding%20with%20Slider.png)

And just like what happened yesterday, no errors were thrown after I uncommented the lines that I have momentarily commented out.

I then tried to let the stepper value control the font size of my paragraph.

One thing I did differently than I did yesterday or the day before was that I wrapped my stepper value inside a `CGFloat` initializer in the first place, even before Xcode ask me to do so.

And, quite interestingly, it worked.

No errors were thrown, and the live preview was working perfectly.

![Control Font Size with Stepper](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/Control%20Font%20Size%20with%20Stepper.png)

I started to believe that this `CGFloat` conversion might have been what is causing the problem.

Probably, the compiler didn’t like being given a number that has not been converted explicitly into a `CGFloat` and went on strike. Xcode, not knowing what has happened, started searching for potential problems that has prevented the code from compiling successfully, and found tons of unrelated, “false positives.”

As to who is to blame, I still believe it is the SwiftUI compiler and the Xcode error-handling mechanism.

To begin with, there is no benefit in having to manually do the conversion: the compiler can simply do it automatically, like it has always been in my previous Swift programming experience; and secondly, even if there is this strange limitation in SwiftUI, Xcode should be aware of this and point this issue out to me directly, instead of giving me countless false positives and wasting me days (literally) before I finally find out the real problem.

I really hope that this issue can be resolved by Apple as soon as possible, so that no one else would be so annoyed and frustrated like I did in the past two days for the same reason.

The next thing I tried to do today was to control the font weight of my text with a `Picker`.

Because font weights are describe using a `Font.Weight` value in Swift, instead of using a `String` value (like `Font.Weight.heavy` instead of `"heavy"`), the actual font weight values cannot be displayed on screen or on a picker in text (imagine trying to “display” an MP3 file in plain text).

![2D Array for Font Weights](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/2D%20Array%20for%20Font%20Weights.png)

I first tried to store the values inside a 2D array: to pair a `String` description with a `Font.Weight` font weight, and group these pairs together.

One thing I failed to realize was that elements inside an array should always be of the same type, and pairing values in different types would cause errors.

I then tried to store these values inside a `Dictionary`, which is something like a more advanced array, but it still had its limitations and didn’t work like I intended it to.

I finally decided to create two independent arrays, one with the `String` descriptions and the other with `Font.Weight` font weights, and use a third `Int` value to pair each description and font weight together logically, instead of actually pairing them together in an array or a `Dictionary`.

![Control Font Weight with Picker](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/Control%20Font%20Weight%20with%20Picker.png)

Once I have figured out how to store the different values, I only needed to link the descriptions with the picker and the font weights with the paragraph.

With a few lines of additional codes, I have also achieved changing font weight of a paragraph with a picker.

The last thing I tried today was to add a context menu, like the iOS 13 and iPadOS style pop-up window that shows the user some contextual actions.

I made the “copy to clipboard action” work on the simulators, but for some reason, the simulator would crash if I tried to store the image to Photos.

At first, I thought it was because I was running the app on a simulator, not on an actual device, that caused the issue, but then I looked into the error carefully and found out it was because I didn’t ask the user for permission before doing so. Mind-blowing, no? 

I had to go to a seperate file called `info.plist` and manually add an entry in order to made the “add to photo library” function work.

I also wanted to scale down the glyphs in the context menu like the way Apple did (mine looks out of scale now), but I looked up all over the internet and still haven’t figured out the exact size to which I need to scale it down, so I just left it untouched.

![Context Menu](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/Context%20Menu.png)

Today marks the end of the first week of this two-week assignment, and I am pretty satisfied about what I have achieved so far.

I have learned how to work with texts, images, and some more advanced UI elements like steppers, toggles, pickers, sliders, and buttons.

I have also gone through a lot of trouble along the way, the biggest of which being the `CGFloat` conversion issue and the resulting “false positive” errors, but most of them have been solved either by my continuous trials, or some helpful information I found on the internet.

One big problem that I have not yet solved is the `keychain` issue that I have run into since yesterday, and I am going to do whatever I can to try to solve it by the end of the next week.

And starting tomorrow, I plan to open at least one—maybe two—new Xcode project using SwiftUI, and hopefully build them into actually apps on my phone by the next Monday, so that I can have something more tangible and interactive to showcase during the lesson.

The code I have worked on this week is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/ContentView.swift).