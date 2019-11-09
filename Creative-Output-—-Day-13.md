**November 9, 2019**

Today, I first started with something simple—creating the color picker interface.

Basically, all I need to do was to built a `Picker`, and its underlying code is quite similar to what I did for choosing font weight on [day seven](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-7). The only difference was that I was choosing `Font.Weight` that day, and I am dealing with `Color` now.

However, because I have been building everything inside a `NavigationView`, the default picker threw me to another screen.

![Lag in Transition](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2013/Lag%20in%20Transition.png)

It had a weird laggy transition in between the screens, and it also broke the hierarchy of the entire list.

I tried to change the style of the picker with the `.pickerStyle()` modifier, like the one I used on day seven, but instead of using a `SegmentedPickerStyle()`, I used a `WheelPickerStyle()` this time.

It at least let the picker stay nice with the rest of the list, but the label is kind of broken.

![Broken Label](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2013/Broken%20Label.png)

I looked up online and found a way to hide the label with a `.labelsHidden()` modifier, and created a custom label in the line above the color picker wheel instead.

I made the color of the label represent the current color selected on the color picker, and it worked really well.

I also put all the items on the list into a couple of `Section` to make the hierarchy clearer to the user.

![Wheel Color Picker](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2013/Wheel%20Color%20Picker.png)

One thing that I have noticed is that, even if I select a different custom color, the program will still create a new card in the default “NYU Violet” color.

I thought that it may be caused the fact that the “bgColor” attribute of the `Course` is not  “bound” to that of the original `Course`, unlike other text fields, so the original `Course` didn’t know that the “bgColor” has been modified, let alone which new color has it been set to.

I added a code to update the “bgColor” value after the user press the “Done” button, and the color picker finally worked.

I also let the “glyph” description automatically convert to lowercased letters, so that the user doesn’t need to worry about the auto-cap issue.

![Working Color Picker](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2013/Working%20Color%20Picker.png)

Now, it is about time to start working with editing courses.

I deleted the old code which only changes the name of the course and let it guide the user to the edit screen.

I tried to use the enumerated “course” directly, but soon realized that it is immutable and I had to create a workaround by actively monitoring which card has been tapped and recording its index.

Besides the color wheel—which is set to the default “NYU Violet” since I didn’t write the code for updating it—I was able to retrieve the information for each course now once I tap them, and I am also able to make some changes, but the changes are made regardless of the button the user tap on (“Done” or “Cancel”), and wouldn’t display on the screen.

![Changes Not Updating](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2013/Changes%20Not%20Updating.png)

Once again, I am bothered with these updating issues.

I first worked on the color problem by letting it find the current color of the course using the `.onAppear()` modifier, which executes the code inside the parentheses once the sheet appears.

I then solve the updating issue by creating a new `Course` to replace the old one that one has been modified, like what I did on [the day before yesterday](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-11), and I let it create a new `Course` only when the “message” is not “**canceled**”, so canceled changes will no longer be updated on the screen.

However, although the canceled changes are not updated on the screen, they have actually been stored inside each `Course` already.

![Canceled Changes being Stored](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2013/Canceled%20Changes%20being%20Stored.png)

I tried to solve this issue by letting the program make a _copy_ of the selected course, and pass the _copy_ to the `EditingView`, instead of passing through the _origianl_ course directly.

One mistake that I made was using `=` to make the copy, instead of creating a brand new `Course` with information based on the original one.

Another annoying aspect about storing `Object` information using “pointer” (I have explained that also on [the day before yesterday](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-11)) is that, when you use `=` to assign one `Object` to another variable, instead of creating a new copy, the computer would just assign the same “pointer” to the other variable, and the two variable becomes practically a mirror image of one another: what ever changes made to one of them will be reflected on the other one at the very same time because they use the same “pointer”. 

I made sure to create a new `Course` instead of copying with `=` this time, and the canceling finally worked.

![Working Canceling](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2013/Working%20Canceling.png)

I have been using this “create new `Object` to copy” command a lot, so I also wrote a custom function called `copy()` inside the `Course` `Class` to make it simpler.

Another thing I did was to delay the animation for a few seconds, so that the user can actually see the changes happening after they are done editing or adding a course and the sheet slides down.

For tomorrow, I plan to find a better way to delete the cards (instead of long pressing), and hopefully get the app running on my computer.

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2013/ContentView.swift).