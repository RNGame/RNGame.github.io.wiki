# General Architecture
The web app is built with Typescript. It uses three JavaScript libraries [p5.js](https://p5js.org/), [plotly.js](https://plotly.com/) and [jQuery](https://jquery.com/). p5.js is used for everything graphics related, plotly.js for creating diagrams on the fly and jQuery to modify DOM-Elements more easily.
## Building with webpack
Because TypeScript has to be transpiled, a bundler is used. This has the benefit of having only a single .js file at the end of the build process that is automatically included by the .html files.

The `npm run build` command builds everything into a dist folder, so the contents of this folder can be served by a webserver.

The webpack.config.js does the following:

1. Takes all Typescript files and builds them into a single main.bundle.js file.
2. Takes the .scss file in the style folder and processes it to regular css.
3. Takes the .html files specified like so:
`    new HtmlWebpackPlugin({
            template: "index.html",
          }),
          new HtmlWebpackPlugin({
            filename: "rngeddon.html",
            template: "rngeddon.html",
            chunks: ["main"],
          }),
`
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
`
    if ($('#game-rngeddon').length) {
      const rngeddon = new RNGeddonController()
      new p5(rngeddon.game())
    }
`