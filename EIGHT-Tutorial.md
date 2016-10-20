## Overview

This tutorial covers how to create a 3D graphics program using the EIGHT library within STEMCstudio. We'll be using the High-Level API features of EIGHT. Later, you can dive deeper into EIGHT using the pages in the documentation.

The complete working code for this tutorial can be found by searching the *STEMC arXiv* using the keywords/phrase *My first EIGHT project*. However, you are encouraged to follow this tutorial and build the complete sample from scratch.

## Assumptions

I'll assume that you already know about [STEMCstudio](https://www.stemcstudio.com), and that you are using **Google Chrome** as your browser.

I also assume that you are somewhat familiar with HTML and JavaScript. You don't have to be an expert in these because you can simply follow along with the tutorial and pick up things as we go along. 

## Getting Started

Starting from  the STEMCstudio Home Page, press the *Code Now* button. This will being you to an empty STEMCstudio workspace. To get us going quickly we'll create a new project using the *New Project* menu option under the *Project Menu* on the toolbar. I recommend that you do this most of the time because it will setup your project correctly with useful features and testing boilerplate. OK, let's do this! Create a New Project and give it an original name such as *My first EIGHT project*.

## The HTML Canvas

If you double-click the `index.html` file then you should see something like this:

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- STYLES-MARKER -->
    <style>
    /* STYLE-MARKER */
    </style>
    <script src='https://jspm.io/system.js'></script>
    <!-- SHADERS-MARKER -->
    <!-- SCRIPTS-MARKER -->
  </head>
  <body>
    <script>
    // CODE-MARKER
    </script>
    <script>
        System.import('./index.js')
    </script>
  </body>
</html>
```

WebGL needs a `WebGLRenderingContext` which is associated with an HTML5 Canvas. So we are going to need to add a `canvas` element. Add the `canvas` tag as the first child of the `body` tag:

```html
  <body>
    <canvas id='my-canvas'></canvas>
    <script>
```

## Start the Engine

Open the `index.ts` file and add the following line at the top:

```typescript
const engine = new EIGHT.Engine('my-canvas')
```

This should give you an error in the gutter of the editor - *Cannot find name 'EIGHT'.*. We need to add the EIGHT library as a dependency of our project! Click the *Settings* icon (cogwheel) and *place a check in the EIGHT checkbox*. After you have done this, the error should go away.

Now lets add a bit more code...

```typescript
const engine = new EIGHT.Engine('my-canvas')
  .size(500, 500)
  .clearColor(1.0, 0.0, 0.0, 1.0)
  .enable(EIGHT.Capability.DEPTH_TEST);

engine.clear();
```

We've set the size of our canvas as well as the color that we want to see when the canvas is cleared.
Finally we actually clear the WebGL canvas.

Now we can run our program using the *Launch Program* icon on the main toolbar. With any luck you should see a bright red square!

Ok, let's tone it down a bit. Change the `clearColor` parameters to use equal parts `0.1` for *red*, *green* and *blue* parameters, but keep the *alpha* value at 1.0.

## Add a Box

Let's add a green cube to our drawing, and some code to render it to the canvas.

```typescript
const engine = new EIGHT.Engine('my-canvas')
  .size(500, 500)
  .clearColor(0.1, 0.1, 0.1, 1.0)
  .enable(EIGHT.Capability.DEPTH_TEST);

const ambients: EIGHT.Facet[] = [];

const box = new EIGHT.Box({contextManager: engine, color: EIGHT.Color.green});

engine.clear();

box.render(ambients);
```

Just in case you are curious, `ambients: EIGHT.Facet[]` (translated as *ambients whose type is an array of Facet*) is used to provide values for the `render` call. What might these be? Well, if you try running the program right now you wont see very much because we have two problems:

1. The `Box` requires some form of illumination.
2. We haven't specified where we are viewing the `Box` from or how it should be projected onto the canvas.

Let's fix both of these by adding a `DirectionalLight` and a `PerspectiveCamera`:

```typescript
const engine = new EIGHT.Engine('my-canvas')
  .size(500, 500)
  .clearColor(0.1, 0.1, 0.1, 1.0)
  .enable(EIGHT.Capability.DEPTH_TEST);

const ambients: EIGHT.Facet[] = [];

const camera = new EIGHT.PerspectiveCamera();
camera.eye.z = 5
ambients.push(camera)

const dirLight = new EIGHT.DirectionalLight();
ambients.push(dirLight)

const box = new EIGHT.Box({contextManager: engine, color: EIGHT.Color.green});

engine.clear();

box.render(ambients);
```

Adding the `camera` and `dirLight` to the `ambients` array is how we get the perspective and illumination information to the `render` call for the `box`. Admittedly, there a lot going on behind the scenes, and I'll explain the inner working later in this tutorial (or elsewhere).

Notice also that I set the `z` coordinate of the camera position, `eye`, to 5. The coordinate frame is a right-handed Cartesian system with the `x`-axis to the right, `y`-axis upwards, and the `z`-axis towards you. By default, the camera looks at the origin, so we're simply moving the camera back from the origin 5 units.

At this point you should have a green square in the middle of the screen.

## Adding an Animation Loop

We're rendering the `box` once in the program. If we were to move the box we would not see the movement. We need to put the `render` call inside an animation loop. In a Web browser, there is a special way of doing this so that the refresh of the canvas is synchronized with the graphics harware refresh. We use the `window.requestAnimationFrame` function and provide the callback function that contains our drawing requests.

Modify the last few lines of your program as follows

```typescript
const engine = new EIGHT.Engine('my-canvas')
  .size(500, 500)
  .clearColor(0.1, 0.1, 0.1, 1.0)
  .enable(EIGHT.Capability.DEPTH_TEST);

const ambients: EIGHT.Facet[] = [];

const camera = new EIGHT.PerspectiveCamera();
camera.eye.z = 5
ambients.push(camera)

const dirLight = new EIGHT.DirectionalLight();
ambients.push(dirLight)

const box = new EIGHT.Box({contextManager: engine, color: EIGHT.Color.green});

/**
 * animate is the callback point for requestAnimationFrame.
 * This has been initialized with a function expression in order
 * to avoid issues associated with JavaScript hoisting.
 */
const animate: FrameRequestCallback = function(timestamp: number) {
  engine.clear();

  const t = timestamp * 0.001
  
  box.R.rotorFromGeneratorAngle({xy:0, yz:1, zx:0}, t)

  box.render(ambients);

  // This call keeps the animation going.
  requestAnimationFrame(animate)
}

// This call "primes the pump".
requestAnimationFrame(animate)
```

All being well, you will have a rotating cube rotating around the x-axis.
We'll discuss how to specify the rotation more geometrically elsewhere.

## Adding TrackBallControls to control the camera using the mouse

It would be nice if we could use our mouse to rotate, pan, and zoom around the box. EIGHT has a convenient utility for this task.

Add the following lines just after creating the box.

```typescript
const trackball = new EIGHT.TrackballControls(camera, window)
// Subscribe to mouse events from the canvas.
trackball.subscribe(engine.canvas)
```

Add the following line inside the animation loop just before drawing the ball.

```typescript
  // Update the camera based upon mouse events received.  
  trackball.update()
```

You should now be able to rotate the camera around the scene, pan, and zoom.

## Updating the Lighting Direction

You will notice that when you rotate the camera around the scene, the box goes dark. We're seeing the sides of the box that aren't illuminated. We can fix this by updating the direction of the light to coincide with the viewing direction of the camera. Add the following line immediately after the update of the trackball but just before the drawing of the box:

```typescript
  // Keep the directional light pointing in the same direction as the camera.  
  dirLight.direction = camera.look - camera.eye
```

If you run your program now, the box will be black (or some other malfunction). What has gone wrong?

The problem is that the vector subtraction operation `look - eye` requires a *Settings* feature called *Operator Overloading* to be enabled. If this feature is not enabled, the operation will be executed directly by the JavaScript runtime, probably returning `NaN`. Click the *Settings* (cogwheel) icon again and put a checkmark in the *Operator Overloading* checkbox.

## Optimizing the Animation Loop

In graphics programs, the creation of temporary objects inside the animation loop can impact performance because it gives the JavaScript garbage collector a lot more work to do. By using Operator Overloading within the animation loop, we are creating temporary objects. Although the performance impact will be minimal in this case, we will look at how to optimize the animation loop. We do this by re-writing the assignment to the `dirLight` `direction` property as follows:

```typescript
  // Keep the directional light pointing in the same direction as the camera.  
  dirLight.direction.copy(camera.look).sub(camera.eye)
``` 

Not only does this have the same effect, you can prove that Operator Overloading is not involed by changing the *Settings* to not enable this feature.

## Next Steps

I suggest that you browse the EIGHT pages on this Wiki but don't try to absorb all the information. You can also  search the *STEMC arXiv* using *EIGHT* as a keyword and using other words to tune your search. There are many examples out there. Finally, EIGHT has API documentation that faithfully represents the code because it was generated from the source code. It also contains link to the source so that you can peek under the covers. There is currently a link to the API documentation in the *Settings* dialog on the STEMCstudio workspace page.

## Summary

We've seen the basics of what you can do with the High-Level EIGHT API. Although it works, there's a lot of mystery about what is going on under the covers and how you might customize it. Rest assured, EIGHT has been designed to be very modular and quite simple so that you can replace parts and create new parts. In another article I'll show how we can poke and prod this sample so that it gives up its secrets. You will soon be a master of EIGHT. 

