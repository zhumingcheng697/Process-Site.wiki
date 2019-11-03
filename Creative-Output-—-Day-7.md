**November 3, 2019**

Yesterday, I’ve been complaining a lot about how commenting out and uncommenting lines can solve errors in SwiftUI, but today, I may have understood what is actually causing this strange issue.

As I tried to achieve what I wanted to do the day before last—to control the padding of a text box using the value from a slider—Xcode, just like always, started to throw me random errors.

But after I commented out all the codes that was actually able to compile before, one interesting error popped up: the program wanted me to wrap my slider value inside a `CGFloat` explicitly.

I checked my declaration of the slider value, and it turned out to be an `Int`.

Normally, the conversion between numeral variables (`Int`, `Double`, and something weirder like `CGFloat`) would happen automatically, but somehow the code just wouldn’t compile this time if I don’t convert it manually.

After I have dealt with this `CGFloat` conversion issue, everything started to work.

![Control Padding with Slider](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/Control%20Padding%20with%20Slider.png)

And just like what happened yesterday, no errors were thrown after I uncommented the lines that I have momentarily commented out.

![Control Font Size with Stepper](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/Control%20Font%20Size%20with%20Stepper.png)

![2D Array for Font Weights](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/2D%20Array%20for%20Font%20Weights.png)

![Control Font Weight with Picker](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/Control%20Font%20Weight%20with%20Picker.png)

![Context Menu](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/Context%20Menu.png)

The code I worked on today is uploaded [here](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%207/ContentView.swift).
