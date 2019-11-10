**November 10, 2019**

The first thing I did today was to add a delete button in the edit menu for deleting courses.

Obviously, long press to delete wasn’t an intuitive gesture, and I deleted the code for that once I got the delete button in `EditingView` running.

I put an extra gap between this button with other controls on the screen, and painted the button red to differentiate it from the others.

I only let this button show up when the user is editing an existing course, as “deleting” doesn’t really make sense if the user haven’t created a new course yet.

![Deleting Course with Button](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2014/Deleting%20Course%20with%20Button.png)

I also let the program warn the user and ask them again if they are sure they want to delete the course when the delete button is pressed.

Another issue I kind of fixed today was the title in the `EditingView` that doesn’t update until the user tap on the “Done” button or scroll on the color wheel.

I had no idea why the color wheel would update the title, but I found out that there are a few hidden options for each `TextField` and I forced the program to create a new `copy()` whenever the user tap on any of the text field or press enter (commit) in any of the text fields.

![Forcing Title to Update](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2014/Forcing%20Title%20to%20Update.png)

It worked fine in the live preview, although I would still prefer to find a way for the title to update in real time as the user type anything in the text field.

I liked the context menu—what I used for copying and saving images on [day seven](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-7)—a lot, so I also added an “Edit” button and a “Delete” button for each of the card.

Of course, I still let the app alert the user before the actual course got deleted, in case the user tap on the button accidentally.

![Deleting with Context Menu](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2014/Deleting%20with%20Context%20Menu.png)

Another thing that I did was to add a “shortcut” to create a “dummy” placeholder for the presentation.

After all, filling all the text fields out isn’t really necessary for a simple demo.

I tried to use a `.onLongPressGesture()` modifier to let this happen when I long press on the “+” button, but the interaction isn’t intuitive enough, and it felt kind of weird.

I then chose to use context menu as well, but for some reason, there is a SwiftUI glitch that makes the app crash when I add a context menu to a button.

At last, I decided to make the `Button` back to an `Image`, color it manually, and let it do its job—what it originally was intended to do as a `Button`—by using the `.onTapGesture()`.

![Adding New Dummy](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2014/Adding%20New%20Dummy.png)

Finally, I started to solve the ultimate issue that I haven’t been able to solve since [day six](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-6)—the `keychain` and `CodeSign` issue that prevents me from building me app on my phone.

I tried updating to the latest [public beta](https://beta.apple.com/sp/betaprogram/) of macOS Catalina, deleting and adding back my Apple ID account in Xcode, and even restore the `keychain` from my old backup, but nothing worked.

Just before I almost began to restore my laptop with an old Mojave backup I had back in September, I followed an instruction online, deleted some `Apple Root Certificates` and `Apple Intermediate Certificates` from my `keychain`, and manually added them back on [Apple’s Certificate Authority website](https://www.apple.com/certificateauthority/).

For some reason I can’t even marginally understand, it worked!

![Successfully Built onto My Device](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2014/Successfully%20Built%20onto%20My%20Device.png)

I was able to build the app onto my phone again!

I still couldn’t believe that I solved this issue that has bothered me literally for a week, and everything worked as intended on my phone—adding courses, editing courses, deleting courses, canceling, context menus, all the alerts and animations—everything.

I am an iOS developer now!

![Working Perfectly on My Device](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2014/Working%20Perfectly%20on%20My%20Device.png)

One last change I made to my app was to add a subtle background color to my app, so that the user can better differentiate the background and the foreground.

I tried to use the usual `.background()` and `.edgesIgnoringSafeArea()` at first, but I soon found out that it would let my cards ignore the safe area as well so that the last cards on the screen would always get cropped off.

I finally used a `ZStack`—I really didn’t know that I would work with this rarely-used stack in this way on the last day—to draw a background as a layer beneath the foreground, and it worked pretty well.

![Subtle Background Color](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2014/Subtle%20Background%20Color.png) 

Today marks the end of this two-week “Creative Output” assignment.

I can proudly say now that I am genuinely satisfied with what I have achieved in the past 14 days.

I started by playing around with text boxes, images, and some more advanced UI elements, and I can create a fully-functioning iOS app now!

Granted, there are still some missing pieces to this app—for example, storing the information inside the device so that the app wouldn’t reload the default courses whenever it relaunches—but for someone who has zero previous app developing knowledge and experience, this is already amazing and totally unimaginable two weeks ago.

I am so glad that I really put in my time and effort in the past 14 days, and I also have to thank the internet for giving me so many pieces of helpful information—without them I probably would never be able to solve the `@ObservedObject` issue, to link different screens with `.sheet()`, or fix the `keychain` and build the app on my phone in such a short time.

The code I have worked on this week is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2014/ContentView.swift), and I have also uploaded the entire Xcode project for the “Courses” app over [here](https://github.com/zhumingcheng697/Process-Site/tree/master/Creative%20Output/“Courses”) for people who might want to build it onto their own devices.