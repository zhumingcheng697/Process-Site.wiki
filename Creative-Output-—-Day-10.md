**November 6, 2019**

Today I am going to add a “add new course” function to my app.

To begin with, I added a button atop my `ScrollView` on the screen.

I used an SF Symbol as the glyph of the button, added some padding around it, and let it append a default `Course` element to the “courses” array that consists of all the courses displayed on the screen.

However, when I tapped on the button in the live preview, nothing changed on the screen.

![Button Not Working](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2010/Button%20Not%20Working.png)

To be honest, I wasn’t so surprised.

I have realized that real-world UI rendering isn’t like what we have been learning on the creative coding class, namely, having a `draw` loop that repeats itself every a few milliseconds: in the app world nothing on the screen is updated until the system tells itself to do so.

In my case, I didn’t find a way to tell the program that the “courses” array has been updated and the screen needs to be refreshed.

I remembered Apple mentioning something about `Binding Object` during WWDC this year, and that’s what was supposed to handle this “update” and “refresh” issue.

However, `Binding` quickly got depreciated when SwiftUI was still in beta, and it changed into some new called `Observable Object` later on.

The problem is, many information online about SwiftUI were published before the creation of this new `Observable Object` thing, so most of the resources I found wasn’t quite useful to me.

![Adding Observed Tag](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2010/Adding%20Observed%20Tag.png)

I tried adding an `@Observed` tag to my array, and also made my “Course” `Class` conform to the `ObservableObject` protocol, but it didn’t work.

No compile-time or run-time errors were thrown, but neither did the screen update as I tap the button.

I began to look into other’s “old” `Binding` code, and tried converting it to the “modern” `Observe` code.

It suddenly occurred to me that it was not each _individual_ `Course` objects that needs to be monitored and tell the program to update and screen, but rather the _array_ of `Course` objects.

But the question is, how am I supposed to turn an array into an `ObservableObject`?

To be an `ObservableObject`, it must first be an `Object`.

![Creating Observable Class](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2010/Creating%20Observable%20Class.png)

What I did (and basically what everyone else did) was to create a new `Class` that stores the array.

This `Class` has to conform to the `ObservableObject` protocol, and also needs to have at least one parameter with a `@Published` tag that tells the program to monitor the changes made to this specific parameter.

I named this `Class` “Schedule” instead of something like “Courses,” as it already have a parameter called “courses” and it is a good practice to name different things very differently so that you won’t get confused when you look at your code after a few days.

![Top-Level Error](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2010/Top-Level%20Error.png)

I got rid of the old “courses” variable and created a new `Schedule` object that has an `@ObservedObject` tag, but the program threw me an error.

It told me something about “wrappers not supported in top-level code.”

I had no idea about what that meant and once again searched online.

I soon found out that these “tags” that I have been referring to have a technical term called “wrappers,” and they can only exist inside a `View`, not outside it.

Because I didn’t want my courses information—which spans dozens of lines—to take up the valuable space inside the main `ContentView`, I restored this “courses” array on the outside and let the “schedule” access this array from the inside.

I also renamed the array and the `Schedule` object from “courses” and “schedule” to “myCourses” and “mySchedule” to make it less confusing, although the old naming is totally correct syntactically.

![Updating Correctly](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2010/Updating%20Correctly.png)

When I fired up live preview and saw the updating work as I expected, I was so, so, so happy!

It should be quite a basic feature for an app to have, but when I saw it actually working after all the trials and failures, I almost jumped out of my bed and started yelling.

One thing I noticed though, was that by appending the new item to the end of the array made it appear at the end of the screen, which is not very obvious.

I tried to insert the new `Course` at the beginning of the array, but because there was no animation, the screen was basically flashing.

I first added an `.animation()` modifier to animate all the cards, but it has this weird animation that started from the bottom-left corner, so I disable to animation of each card using an `.animation(nil)` modifier, and stack all the cards inside a `VStack` and animate the `VStack` instead.

![Spring Animation](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2010/Spring%20Animation.png)

I used a “spring” animation this time and it has a very nice bouncy effect when the screen updates.

I also messed around with the padding and spacing a little bit, so that the cards won’t get cropped out when they bounce into the screen.

For tomorrow, I plan to create some way for the user to type in the custom information for the course they want to add, instead of adding default placeholders as I have been doing today.

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2010/ContentView.swift).