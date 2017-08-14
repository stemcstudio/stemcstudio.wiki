EIGHT provides objects which isolate you from the complexities of WebGL. Broadly speaking, these objects divide into two camps; those objects that are drawable, and those objects that are used to support the drawing.

## Drawable Classes

The following classes are provided for convenience.

| Class          | Description                                             |
| -------------- | ------------------------------------------------------- |
| Arrow          | Cone and Cylinder                                       |
| Basis          | Three Lines that may be used to represent basis vectors |
| Box            | Cuboid                                                  |
| Curve          | Parametric curve                                        |
| Cylinder       |                                                         |
| Grid           | Parametric surface                                      |
| HollowCylinder | Cylinder with a Hole                                    |
| Sphere         |                                                         |
| Tetrahedron    |                                                         |

## Support Classes

The following is a sampling including some of the most common support classes.

| Class             | Description                                      |
| ----------------- | ------------------------------------------------ |
| Engine            | Wrapper for WebGLRenderingContext                |
| Scene             | Collection of Drawable objects                   |
| Facet             | Provides WebGLProgram uniform parameters         |
| PerspectiveCamera | Facet that provide projection and view matrices  |
| DirectionalLight  | Facet that provides direction vector and a color |
| TrackballControls | Used to manipulate a camera                      |
| Trail             | Used to draw a history of an object              |
| Group             | Used to group objects together                   |

## Sample HTML

Most of the following HTML code is standard, the crucial difference is the addition of the `canvas` tag and the `my-canvas` identifier that we will refer to in the script code.

```html
<!doctype html>
<html>
  <head>
    <!-- STYLES-MARKER -->
    <style>
    /* STYLE-MARKER */
    </style>
    <script src="https://jspm.io/system@0.19.34.js"></script>
    <!-- SHADERS-MARKER -->
    <!-- SCRIPTS-MARKER -->
  </head>
  <body>
    <canvas id='my-canvas'></canvas>
    <script>
    // CODE-MARKER
    </script>
    <script>
    System.defaultJSExtensions = true
    System.import('./index')
    </script>
  </body>
</html>
```

## Sample Script

```typescript
import { Engine, Capability, Scene } from 'davinci-eight'
import { Facet, PerspectiveCamera, DirectionalLight } from 'davinci-eight'
import { Box } from 'davinci-eight'
import { Color } from 'davinci-eight'
import { TrackballControls } from 'davinci-eight'

const engine = new Engine('my-canvas')
  .size(600, 600)
  .clearColor(0.1, 0.1, 0.1, 1.0)
  .enable(Capability.DEPTH_TEST)

const scene = new EIGHT.Scene(engine)

const ambients: Facet[] = []

const camera = new PerspectiveCamera()
camera.eye.scale(5)
ambients.push(camera)

const dirLight = new DirectionalLight()
ambients.push(dirLight)

const trackball = new TrackballControls(camera, window)
trackball.subscribe(engine.canvas)

// Create drawables such as Arrow, Box, Curve, Grid, Sphere, Cylinder.
// Add them to the scene here...
const body = new Box(engine, {color: EIGHT.Color.green})
scene.add(body)

// const stats = new Stats()
// document.body.appendChild(stats.dom)

/**
 * Animates the scene.
 */
const animate = function(timestamp: number) {
  // stats.begin()
  engine.clear()

  trackball.update()

  dirLight.direction = camera.look - camera.eye
  // dirLight.direction.copy(camera.look).sub(camera.eye)

  // Manupulate the X (Position) and R (Attitude)
  // properties of your scene objects here...

  scene.draw(ambients)
  // stats.end()
  requestAnimationFrame(animate)
}

requestAnimationFrame(animate)
```
