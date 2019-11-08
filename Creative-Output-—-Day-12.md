**November 8, 2019**

The day for some UI design has finally come.

Today, I first began by designing the edit screen (which could very likely also work as the adding / inputting screen) for my app.

I knew I wanted to create a list of all the information of a course for the user to edit, so I first created a `List` of `HStack` that consists of a title and a text field where the user can type words in.

I also put everything inside a `NavigationView` to provide a better hierarchy.

![EditingView](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2012/EditingView.png)

To preview the editing view in real time, I originally wanted to preview it with a random course in “myCourses”—the array of real courses that I will take next semester—but text fields required that I use a `@Binding` `Object`—the troublesome “tags” or “wrappers” that had bothered me for a long time—and everything just wouldn’t work.

My workaround was to add a placeholder `Course` inside the `EditingView` and add a `@State` wrapper to use it as the `@Binding` `Object`. (I know it probably does’t make any sense, and I still don’t know what’s the difference between `@Binding`, `@State`, and `@ObservedObject`.)

The next big puzzle to solve was to link each `Course` on the screen with the `EditingView`.

Potentially, I could also wrap everything inside my `ContentView` in a `NavigationView` and add a `NavigationLink` that takes the user to the `EditingView`, but the problem is, I have been using a custom `CourseView` to display my course information, and, any way, it just wouldn’t work.

![Navigation not Working](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2012/Navigation%20not%20Working.png)

It either creates a huge blank atop everything, or it simply let all the courses disappear.

I wasn’t even able to get to the place to add the `NavigationLink`.

Another way to link views together is something called “modal.”

It provides a fluid animation of a card covering up the screen and moving away, like what some first-party Apple apps do in the latest iOS 13.

The code for it was something like `PresentationButton()` in the times of SwiftUI beta testing, but was removed afterwards. Later on, a `.sheet()` modifier got added to take its place.

But just like the `ObeservableObject` issue I went into on [the day before yesterday](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-10), the information online have also been conflicting and misleading.

![Showing up when Adding](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2012/Showing%20up%20when%20Adding.png)

After adding a few `@State` variables into my `ContentView`, I was at least able to let the `EditingView` pop up when I pressed the “+” button.

I also tried to add some functions such as “Done” or “Cancel” but they didn’t seem to work.

The sheet appears but doesn’t do anything.

I looked up online again and saw someone added a function as a parameter to the view, and let the program execute the function when the view is closed.

I took that idea and implemented on my app.

![Adding but not Clearing Cache](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2012/Adding%20but%20not%20Clearing%20Cache.png)

Amazingly, it worked!

I was finally able to create a custom course.

One thing that I caught my eyes was that when a new course has been added, the user input cached inside the `EditingView` is not cleared, and when the user tries to add a new course, the old information remained there.

I tried creating a new “course” each time the button has been pressed, so that old entries would affect newer ones, and it worked out just as I expected.

![Cache Cleared](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2012/Cache%20Cleared.png)

Another problem was that the program doesn’t know if the user has pressed “Cancel” or “Done,” and it created a new course no matter what.

I first tried to manipulate the name for of each course, for instance, change the name to “canceled” when the user cancel the changes they have made, but then I realized that a user might just type in the word “canceled” as the name for their course, whether intentionally or accidentally, and it would break the program.

My workaround this time was to add a hidden parameter in each `Course` called “message.” Normally, its value would be an empty `""`, and the user wouldn’t be able to access or manipulate it. If the user choose to “cancel” their changes, the “message” would then be set to `"**canceled**"` (I added the asterisks just for fun and clarity), and when it program read this message, it would revert everything instead of adding a new course.

I also added an alert feature that prevent the user from adding a new course when there are any blanks.

![Alert for Blanks](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2012/Alert%20for%20Blanks.png)

Now that I have “message” at my disposal, I also added once another feature to set the title of the edit menu to “New Course” when a new course is being added (using a special “message”), and it would change to the real name of the course once the user press “Done”.

And then, I also added the field for “glyph”, giving users even more freedom in customizing their course cards.

Another thing I only noticed now is that, because of a default setting in iOS, the first letter typed into any text field would always be capitalized automatically, whereas all the descriptions for SF Symbols are lowercased, so the user would have to manually lowercase the first letter after they type it down.

![Customizable Glpyh](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2012/Customizable%20Glpyh.png)

For tomorrow, I plan to let the users edit existing courses on the screen as well, and add an option for customizing colors if time permits.

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2012/ContentView.swift).