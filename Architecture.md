# General Architecture
The web app is built with Typescript. It uses three JavaScript libraries [p5.js](https://p5js.org/), [plotly.js](https://plotly.com/) and [jQuery](https://jquery.com/). p5.js is used for everything graphics related, plotly.js for creating diagrams on the fly and jQuery for modifying DOM-Elements more easily.
## Building with webpack
Because TypeScript has to be transpiled, a bundler is used. This has the benefit of having only a single .js file at the end of the build process that is automatically included by the .html files.

The `npm run build` command builds everything into a dist folder, so the contents of this folder can be served by a webserver.

The webpack.config.js does the following:

1. Takes all Typescript files and builds them into a single main.bundle.js file.
2. Takes the .scss file in the style folder and processes it to regular css.
3. Takes the .html files specified like so:
```
new HtmlWebpackPlugin({
    template: "index.html",
}),
new HtmlWebpackPlugin({
    filename: "rngeddon.html",
    template: "rngeddon.html",
    chunks: ["main"],
}),
```
   and copies them into the dist folder and includes the generated .js and .css file in the HTML.
4. It also copies the res folder over to the dist folder, in order to have the resources(sounds and images) included in the build package output as well.

This build script gets automatically called by GitHub actions when a new commit was pushed to the main branch, so it can automatically deploy the new changes.

The GitHub action used for this uses the branch gh-pages to generate a subtree of the repository including only the build output, in order for it to be served by GitHub pages.

# Application Architecture
All of the source code can be found in the src and especially in the src/ts folder.

In the src folder are the html files.
There is the index.html file which represents the main menu and there is the game specific html file file rngeddon.

This app was built with modularity in mind. That is why everything game related is contained in its own html file. While the index.html serves as a main menu, which allows to navigate to the games themselves.

In the source folder is also a main.ts the code in this file is the starting point for every html file. If the game .html file was detected in there the game will be started. For RNGeddon this works like so:
```
if ($('#game-rngeddon').length) {
  const rngeddon = new RNGeddonController()
  new p5(rngeddon.game())
}
```

This code snippet simply looks for a tag only present in the rngeddon.html file and if it finds it its starts the RNGeddon game controller.

## RNGeddon Gamecontroller
The rngeddon.ts file keeps the RNGeddonController class. This controls everything game related and uses models and classes from the other folders in the src/ts folder. It implements the GameControllerInterface which basically requires the Controller class to have a method named game, that starts a p5.js instance.

The RNGeddon controller itself has the p5.js sketch which is a function that gets called when the game function was called.

The most important function here is the p.draw() function. This function gets called by p5.js every frame. This function should be kept clean for clarity. That is why in RNGeddon most of the models(Earth, Player, Meteor) have their own draw function that gets called by the main draw function every frame. This means that the models themselves can hold their own state. The Controller then only manages these models by the information they share over their public member variables.

## RandomNumberGenerator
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

