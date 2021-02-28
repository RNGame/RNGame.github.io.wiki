The unique feature of this app is that the user can change parameters of the random numbers generation that are being used for game related decisions (meteor angle, meteor speed).

The Random number generators as well as the ui elements for it are contained in the RandomNumberGenerator class.

It can be instanced like this:

```
private meteorSpeedGenerator: RandomNumberGenerator = new RandomNumberGenerator(
    "meteorSpeedContainer",
    "Meteor Speed",
    "Speed value(lower is faster)",
    "Count",
    {
      mean: new SliderInput(10, 10000, 1000, "Mean", "meteorSpeedContainer", 1),
      sd: new SliderInput(10, 10000, 100, "Standard deviation", "meteorSpeedContainer", 1),
      min: new SliderInput(10, 10000, 1000, "Minimum speed", "meteorSpeedContainer", 1),
      max: new SliderInput(10, 10000, 2000, "Maximum speed", "meteorSpeedContainer", 1),
      lambda: new SliderInput(-2, 2, 1, "Lambda", "meteorSpeedContainer", 0.1),
    },
    "normal",
    false
  );
```

The UI Elements get renderered inside the div which class is specified by the first constructor argument(in this case "meteorSpeedContainer"). It also gets supplied with name of the Generator, the axis descriptions and then an object of slider and the default distribution(in this case "normal").

Also there are Inputs for every variable that can be modified and is relevant to at least one distribution(mean, sd[standard deviation], min, max, lambda).
* Normal distribution
  * mean
  * sd (standard deviation)
* Uniform distribution
  * min
  * max
* Exponential distribution
  * lambda (rate)

These inputs can be a slider or a static value. Either way they have to implement the GeneratorInput interface.

In the example above every parameter is filled with a slider. They also have to be constructed with the class of the div it should get rendered in, as well as the minimum and maximum selectable by the slider, the step, a default value and its name.

The RandomNumberGenerator class also renders a select, to switch between the different distributions. There is also an optional parameter for a callback, that gets called when the the distributions are being switched.