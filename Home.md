Welcome to the OneSparkJs JavaScript game engine wiki! OneSparkJs is a powerful and flexible game engine that enables developers to create 2D games and applications using HTML5 Canvas and JavaScript. With OneSparkJs, you can leverage the latest web technologies to build immersive games and applications that can be played on desktop and mobile devices alike.

OneSparkJs provides a wide range of features and capabilities, including physics simulations, audio playback, user interface components, and more. The engine is designed to be easy to use and extend, with a clean and intuitive API that enables developers to quickly get up and running with their projects. Whether you're a beginner or an experienced developer, OneSparkJs provides the tools you need to create high-quality games and applications that engage and delight users.

This wiki is designed to be a comprehensive resource for developers working with the OneSparkJs game engine. Here you'll find detailed documentation on the API functions and types provided by the engine, as well as tips and tricks for building great games and applications. We hope you find this wiki helpful, and we look forward to seeing what you create with OneSparkJs!

## $1S Root Namespace

* **[$1S.Application](/SparkInnovationsCorp/OneSparkJs/wiki/$1S.Application)**: Provides methods for loading and starting applications, manipulating clocks, and registering extensions.
* **$1S.Assets**: Provides methods for loading audio files, images, sprite loops, and tilesets.
* **$1S.Helper**: Provides a method for generating unique IDs and other common functions.
* **$1S.Audio**: Provides methods for preloading, playing, and stopping audio files and elements.
* **$1S.IO**: The OneSparkJs input manager supports a wide range of event types to handle user input on different devices and platforms. These include mouse events like click, move, enter, and leave, as well as touch events like tap, double-tap, swipe, and pinch. Additionally, the manager supports device motion and orientation events like device shake, device motion, and device orientation. There is also support for visibility change events, which are triggered when a tab or window becomes hidden or visible. The manager provides a flexible system for attaching event handlers with customizable priorities and regions, allowing for precise control over how input is handled in different parts of an application.
* **$1S.Physics**: Physics engine, collisions, modifiers.
* **[$1S.Renderer](/SparkInnovationsCorp/OneSparkJs/wiki/$1S.Renderer)**: The 2D Renderer can be compared to a stage where visual elements, known as "stage props," can be independently moved, scaled, and rotated. These props can include simple shapes, images, and animations. Similarly, the Renderer has a canvas on which the stage props are drawn, like a physical stage with props and a backdrop. The Renderer supports various capabilities such as handling complex animated sprites and layering stage props by priority or z-depth. Events are emitted to objects inheriting from stage props, such as onInit, onStageShow, onStageHide, onDraw, onTick, onResize, and onDispose. Stage props have their own local drawing context, which is drawn onto the stage context and aligned based on a local orientation object (x,y,z,rotation,ect), including TopLeft, TopRight, Centered, BottomLeft, or BottomRight. Specialty props, such as Sprite and Tileset props, are included with more advanced animation and tiling capabilities.

* **$1S.UI**: Defines different types of UI components, animation modifiers, and UI controls.
* **$1S.import(alias, file, parent = null):** Loads a single JavaScript file and returns a Promise that resolves to the custom type registered under the given alias.
* **$1S.include(files, parent = null, callback = null):** Loads one or more JavaScript files and executes them. It accepts the names of the files to load, the name of a parent file (if any), and an optional callback function to be called when all files have been loaded or if an error occurs during loading.
* **$1S.registerType(type, alias)**: Registers a custom type under a given alias.
* **$1S.getType(alias)**: Returns the custom type registered under the given alias.
* **$1S.getTypeAsync(alias)**: Returns a Promise that resolves to the custom type registered under the given alias.

***

## Complete Public API (To be documented)

     global.$1S = {
          Application: {
               ExtensionType: OneSparkJs.Application.ExtensionType,
               load: OneSparkJs.Application.load,
               start: OneSparkJs.Application.start,
               startClock: OneSparkJs.Application.startClock,
               stopClock: OneSparkJs.Application.stopClock,
               get: OneSparkJs.Application.get,
               registerExtension: OneSparkJs.Application.registerExtension
          },
          Assets: {
               getAudio: OneSparkJs.Assets.Ext.getAudio,
               getImage: OneSparkJs.Assets.Ext.getImage,
               getSpriteLoop: OneSparkJs.Assets.Ext.getSpriteLoop,
               getTileset: OneSparkJs.Assets.Ext.getTileset
          },
          Audio: {
               preload: OneSparkJs.Audio.Ext.preloadAudio,
               play: OneSparkJs.Audio.Ext.playAudio,
               stop: OneSparkJs.Audio.Ext.stopAudio,
               stopAll: OneSparkJs.Audio.Ext.stopAllAudios
          },
          Helper: {
               newId: OneSparkJs.Helper.newId,
          },
          IO: {
               Input: {
                    EventType: OneSparkJs.InputEventTypes,
                    attach: OneSparkJs.Inputs.Ext.attach,
                    release: OneSparkJs.Inputs.Ext.release,
                    clear: OneSparkJs.Inputs.Ext.clear
               },
               loadJSON: OneSparkJs.IO.loadJSON,
          },
          Physics: {
               Type: {
                    PhysicsBound: OneSparkJs.Physics.PhysicsBound
               },
               Motion: {
                    Thrust: OneSparkJs.Physics.ThrustModifer,
                    Friction: OneSparkJs.Physics.FrictionModifier,
                    EnvironmentalGravity: OneSparkJs.Physics.EnvironmentalGravityModifier,
                    GravitationalAttraction: OneSparkJs.Physics.GravitationalAttractionModifier,
                    Bounce: OneSparkJs.Physics.BounceModifier,
                    WrapAround: OneSparkJs.Physics.WrapAroundModifier,
                    RotateTowardsVector: OneSparkJs.Physics.RotateTowardsVectorModifier
               },
               Collisions: {
                    Modifiers: {
                         Bounce: OneSparkJs.Physics.BounceCollision
                    },
                    createBox: OneSparkJs.Physics.Ext.createCollisionBorderBox,
                    createHexagon: OneSparkJs.Physics.Ext.createCollisionBorderHexagon,
                    getAbsoluteBorder: OneSparkJs.Physics.Ext.getAbsoluteBorder
               },
               Spacial: {
                    doPolygonsIntersect: OneSparkJs.Physics.Ext.doPolygonsIntersect,
                    doLinesIntersect: OneSparkJs.Physics.Ext.doLinesIntersect,
                    isPointInsidePolygon: OneSparkJs.Physics.Ext.doPolygonsOverlap
               }
          },
          Renderer: {
               Type: {
                    Vertex: OneSparkJs.Renderer.Vertex,
                    SortBy: OneSparkJs.Renderer.SortByEnum,
                    Stage: OneSparkJs.Renderer.StageType,
                    Render2D: {
                         AlignOn: OneSparkJs.Renderer2D.AlignOnEnum,
                         Orientation: OneSparkJs.Renderer2D.Orientation,
                         Prop: OneSparkJs.Renderer2D.StagePropType,
                         Sprite: OneSparkJs.Renderer2D.SpritePropType,
                         Tileset: OneSparkJs.Renderer2D.TilesetPropType,
                         Transform: {
                              TransformType: OneSparkJs.Renderer2DTransform.TransformType,
                              AnchorType: OneSparkJs.Renderer2DTransform.AnchorTypeEnum,
                              AnchorTransform: OneSparkJs.Renderer2DTransform.AnchorTransformType
                         }
                    },
               },
               Canvas: {
                    setState: OneSparkJs.Canvas.setState,
                    getState: OneSparkJs.Canvas.getState,
                    getContext: OneSparkJs.Canvas.getContext,
                    getSize: OneSparkJs.Canvas.getSize,
                    getStyle: OneSparkJs.Canvas.getStyle,
                    publish: OneSparkJs.Canvas.publish,
                    setFullScreen: OneSparkJs.Canvas.setFullScreen
               },
               register: OneSparkJs.Renderer.Ext.register,
               render: OneSparkJs.Renderer.Ext.render,
               destroy: OneSparkJs.Renderer.Ext.destroy,
               get: OneSparkJs.Renderer.Ext.get,
               getActiveName: OneSparkJs.Renderer.Ext.getActiveName,
               switchTo: OneSparkJs.Renderer.Ext.switchTo
          },
          UI: {
               UiType: OneSparkJs.UI.UiType,
               Animate: {
                    moveTo: OneSparkJs.UI.MoveToModifer,
                    fade: OneSparkJs.UI.FadeModifer
               },
               Controls: {
                    TextBox: OneSparkJs.UI.TextBoxControl,
                    Button: OneSparkJs.UI.ButtonControl,
                    Label: OneSparkJs.UI.LabelControl
               }
          },
          import: OneSparkJs.Module.importType,
          include: OneSparkJs.Module.include,
          registerType: OneSparkJs.Module.registerType,
          getType: OneSparkJs.Module.getType,
          getTypeAsync: OneSparkJs.Module.getTypeAsync
     };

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
