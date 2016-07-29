# EIGHT

## Overview

EIGHT is the name of a JavaScript library that is distributed with STEMCstudio that provides functionality for 3D graphics using WebGL. The name EIGHT derives from the use of Geometric Algebra in the library.
 
EIGHT provides a layered Application Programming Interface (API) for convenience and flexibility. The High-Level functionality is appropriate for simulating Physics. The Low-Level functionality is appropriate for geometric explorations and high performance computer graphics.

This documentation is tailored to the use of EIGHT from STEMCstudio.  

## High-Level API

EIGHT provides objects which isolate you from the complexities of WebGL. Broadly speaking, these objects divide into two camps; those objects that are drawable, and those objects that are used to support the drawing.

### Drawable Classes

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

### Support Classes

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

### Sample HTML

```html
<!doctype html>
<html>
  <head>
    <style>
    /* STYLE-MARKER */
    </style>
    <script src="https://jspm.io/system.js"></script>
    <!-- SHADERS-MARKER -->
    <!-- SCRIPTS-MARKER -->
  </head>
  <body>
    <canvas id='canvas'></canvas>
    <script>
    // CODE-MARKER
    </script>
    <script>
    System.import('./index.js')
    </script>
  </body>
</html>
```

### Sample Script

```typescript
const engine = new EIGHT.Engine('canvas')
  .size(600, 600)
  .clearColor(0.1, 0.1, 0.1, 1.0)
  .enable(EIGHT.Capability.DEPTH_TEST)

const scene = new EIGHT.Scene(engine)

const ambients: EIGHT.Facet[] = []

const camera = new EIGHT.PerspectiveCamera()
camera.eye.scale(5)
ambients.push(camera)

const dirLight = new EIGHT.DirectionalLight()
ambients.push(dirLight)

const trackball = new EIGHT.TrackballControls(camera, window)
trackball.subscribe(engine.canvas)

// Create drawables such as Arrow, Box, Curve, Grid, Sphere, Cylinder.
// Add them to the scene here...
const body = new EIGHT.Box({color: EIGHT.Color.green})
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

## Low-Level API

When using the low-level functionality you get to control both the data that is provided to the graphics pipeline as well as the program that is used to process the data. 


As with other libraries, you will find a link to the library documentation in the `Settings` dialog on the STEMCstudio workspace page.
