**November 7, 2019**

[Yesterday](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-10) I have been trying to create an `ObservableObject` to let the screen automatically update when the a new course has been added, and, although the journey has been quite uneasy, I managed to let it work, at least with placeholders.

After I got up today, I though that the adding course UI can wait, and that I should probably work more on the technical side today, focusing on how to _edit_ the information for each course after figuring out how to _add_ one.

I originally thought that this would be quite an easy thing to do.

![Button Editing not Working](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2011/Button%20Editing%20not%20Working.png)

I added a line of code inside the `Button`, and wanted to change the name of the second course in the array to “This is Another Test.”

However, it wasn’t working.

It was again the refreshing issue.

I tried making each `Course` an `ObservableObject`, but it still didn’t solve the problem.

I looked up online and found out that some people have been using the index of the array element to enumerate through an array, like `ForEach(0..<courses.count)`, instead of enumerating the array elements directly, like `ForEach(courses)`.

![Old Cards are Gone](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2011/Old%20Cards%20are%20Gone.png)

I tried to do so with my code, and, although the new cards do update their name, the old cards on gone!

I thought maybe it was because the program never updated the length of the array, so it was always displaying 5 cards only—the number of cards there originally was in the array.

And then I thought, if _adding_ an entire `Course` element in the array would work, what about _modifying_ an entire `Course` element?

My limited theoretical CS knowledge tells me that each `Object` reserves a special “pointer” inside the memory of the computer, and since I have been modifying the “name” attribute for each course only, the “pointer” value for the entire course hasn’t changed, so probably the program just thought that everything is unchanged. But when I added a new course to the array, a new “pointer” value got created, and the program knew something is changed.

It all makes sense now.

![Button Editing Working](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2011/Button%20Editing%20Working.png)

What I then did was to try accessing the information of the course I wanted to edit, and create a new course based on this information to take its place. Instead of using the new “name” to replace the old “name”, I am now using a new “course” to replace the old “course” entirely.

Just as I expected, everything worked after I changed my way of editing courses information.

One thing I only realized later was that, there is no way I would actually try to edit an arbitrary course by taping a button on top of everything.

I would either have to added a special edit button for every course, which sounds like a very bad idea to me, or I would need to add a tap gesture for each course so that the program knows which course does the user want to edit.

I have worked with tap gestures when creating animations on [day four](https://github.com/zhumingcheng697/Process-Site/wiki/Creative-Output-—-Day-4), and adding a edit function to the tap wasn’t that hard.

![Unable to Modify with Tap](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2011/Unable%20to%20Modify%20with%20Tap.png)

I knew that modifying a single attribute of the course like “name” wouldn’t work, so I tried to modify the entire course firstly.

However, because the “course” inside the `ForEach()` loop is very like passed as an immutable value, I wasn’t able to change it to a new `Course`.

An error was thrown.

I realized that I would have to modify the `Course` inside “mySchedule” directly, but I didn’t know how to pair the enumerated “course” inside the `ForEach()` loop with its “original self” inside “mySchedule.”

Enumerating index within the `ForEach()` loop also wasn’t an option for me, since it would make old cards disappear as I have found out earlier.

Just before I almost wanted to give up, I realized that I could let the program “manually” _search_ for the “original self” of the course inside “mySchedule” and return its index.

![Tap Editing Working](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2011/Tap%20Editing%20Working.png)

I looked up on how to use the `firstIndex(where:)` function, and compare the “id” for each “course”—which is something very helpful that Swift automatically generated for me after I made the `Course` Class `Identifiable`— to determine if there is a match.

Miraculously, it worked!

It also gave me a very subtle fade in fade out animation when I tapped on the card, which is kind of nice.

After figuring out _adding_ and _modifying_, what comes next?

![Long Press to Edit.png](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2011/Long%20Press%20to%20Edit.png)

_Deleting_, of course.

I used some similar code for a long press gesture, and let the user delete a course by long pressing on it.

Of course, these gestures are momentary “prototypes” for the time being, and I am definitely going to work on the UI and UX for it tomorrow, but seeing it working is still quite satisfying.

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%2011/ContentView.swift).