Welcome to the OneSparkJs JavaScript game engine wiki! OneSparkJs is a powerful and flexible game engine that enables developers to create 2D games and applications using HTML5, CSS3, and JavaScript. With OneSparkJs, you can leverage the latest web technologies to build immersive games and applications that can be played on desktop and mobile devices alike.

OneSparkJs provides a wide range of features and capabilities, including physics simulations, audio playback, user interface components, and more. The engine is designed to be easy to use and extend, with a clean and intuitive API that enables developers to quickly get up and running with their projects. Whether you're a beginner or an experienced developer, OneSparkJs provides the tools you need to create high-quality games and applications that engage and delight users.

This wiki is designed to be a comprehensive resource for developers working with the OneSparkJs game engine. Here you'll find detailed documentation on the API functions and types provided by the engine, as well as tips and tricks for building great games and applications. We hope you find this wiki helpful, and we look forward to seeing what you create with OneSparkJs!

## Namespaces

* **[$1S.Application](/SparkInnovationsCorp/OneSparkJs/wiki/$1S.Application)**: Provides methods for loading and starting applications, manipulating clocks, and registering extensions.
* **$1S.Assets**: Provides methods for loading audio files, images, sprite loops, and tilesets.
* **$1S.Helper**: Provides a method for generating unique IDs.
* **$1S.Audio**: Provides methods for preloading, playing, and stopping audio files and elements.
* **$1S.IO.Input**: Provides methods for attaching and releasing event listeners for input devices, such as keyboards and mice.
* **$1S.IO**: Provides a method for loading JSON files.
* **$1S.Physics.Type**: Defines a bounding box or other shape used in physics calculations.
* **$1S.Physics.Motion**: Defines different types of motion modifiers that can be applied to simulate various physical phenomena in an application or game.
* **$1S.Physics.Collisions**: Defines collision modifiers and methods for creating collision border boxes and hexagons.
* **$1S.Physics.Spacial**: Provides methods for performing spacial calculations related to physics.
* **$1S.Renderer**: Render engine methods and objects.
* **$1S.UI**: Defines different types of UI components, animation modifiers, and UI controls.

## Root Endpoints

These endpoints are related to managing external JavaScript classes and resources in a game project. They allow developers to load and manage dependencies and custom types in a OneSparkJs application, providing a flexible and efficient way to structure and organize their code.

* **$1S.import(alias, file, parent = null):** Loads a single JavaScript file and returns a Promise that resolves to the custom type registered under the given alias.
* **$1S.include(files, parent = null, callback = null):** Loads one or more JavaScript files and executes them. It accepts the names of the files to load, the name of a parent file (if any), and an optional callback function to be called when all files have been loaded or if an error occurs during loading.
* **$1S.registerType(type, alias)**: Registers a custom type under a given alias.
* **$1S.getType(alias)**: Returns the custom type registered under the given alias.
* **$1S.getTypeAsync(alias)**: Returns a Promise that resolves to the custom type registered under the given alias.

***

### Example of a stage :

const PortraitContainer = await **$1S.import**("PortraitContainer", "../container/portrait.js");

class Start extends $$1S.Renderer.Type.Stage {

     onInit(properties) {
          //creates a portrait 16:9 container we use to control out view port aspect ratio with
          this.container = new PortraitContainer({ parent: this });
          this.registerProp(this.container, {}, 10000);

          //more code goes here****
     }

     //fires when the stage this is on is shown
     onShowStage(properties) {
     }

     //fires when the stage this is on is hidden
     onShowStage(properties) {
     }

     //runs every clock tick
     onTick(timeStamp, deltaTime) {
     }

     //draws our page onto its local canvas context
     onDraw(context) {
     }

     onResize(w, h) {
     }

     onDestroy() {
     }

}

**$1S.registerType**(Start, "Start");


***

A stage class in OneSparkJs is responsible for rendering visual elements in the game. It is like a screen that can be turned on and off or swapped with other stages. Stages contain all the visual elements of a game, such as UI and game objects. To use a stage, it must first be registered with the engine. The first line of the code imports a stage prop class from another JavaScript file, which is then registered with this stage.
