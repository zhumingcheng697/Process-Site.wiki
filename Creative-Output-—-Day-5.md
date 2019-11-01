**November 1, 2019**

Today, I wanted to add some basic, default iOS UI elements into my app.

To begin with, I added a `Stepper`.

In short, a `Stepper` is a combination of two “+” and “-” buttons that can manipulate the value of an integer variable.

Originally, I wanted to use this stepper to control the font size of my paragraph: tapping the “+” will increase the font size, whereas tapping the “-” will decrease the font size.

To do so, I just needed to declare a `@State` variable, and use the stepper to control it.

However, it is always easier said than done.

![Unable to Set Changing Font Size](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%205/Unable%20to%20Set%20Changing%20Font%20Size.png)

I went through a lot of trouble letting the stepper control the value of the variable (although I named the variable as `fontSize`, sometimes I can simply refer to it as `fontSize`, but sometimes I have to refer to it as `$fontSize` or `self.fontSize`, and I still haven’t figure out why), and even after the stepper and the variable can work harmoniously together, the paragraph just won’t accept the variable as its font size.

From what I have understood now, the modifier that changes the font size of a `Text` can only accept hardcoded values and will throw an error if it receives anything other than a definitive number.

I then decided to use the stepper to change the price of the AirPods instead.

After some adjustments, I opened live preview, and the stepper finally started working.

![Working Stepper](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%205/Working%20Stepper.png)

And then, I wanted to add a slider.

Working with sliders turns out to be even more complicated than working with steppers.

To begin with, the strange reference rule that sometimes includes a `$` sign still applies here, and the syntax provided in Apple’s official documentation is actually wrong.

When I added a slider onto my view, the suggested syntax was `Slide(value: )`, which only asked for the variable the slider controls—there is no reference of the maximum or minimum value the variable can reach.

I haven’t realized this issue earlier, and the only thing I have noticed is that Xcode kept throwing me weird errors that point to other unrelated location.

![Unable to Set Changing Padding](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%205/Unable%20to%20Set%20Changing%20Padding.png)

After doing some research online, I finally found out that the correct syntax is `Slide(value: , in: , step: )`, which asked not only for the variable, but also for the range and the step.

My original idea was to allow the slider to adjust the spacing between the texts, but just as I expected, the `.padding()` modifier also accepts hardcoded values only, and I had to do something different.

At last, I chose to use the slider to change a number in the paragraph—the IP rating.

After doing some minor changes, I also made the slider work, although not in the way I previously wanted to.

I also added some paddings and switched to another accent color, just to try out different effects that SwiftUI offer.

![Working Slider](https://github.com/zhumingcheng697/Process-Site/blob/master/Creative%20Output/Day%205/Working%20Slider.png)