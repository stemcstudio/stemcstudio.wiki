## Overview

This tutorial covers how to create a 3D graphics program using the EIGHT library within STEMCstudio. We'll be using the High-Level API features of EIGHT. You can dive deeper into EIGHT using the pages in the documentation.

## Getting Started

I'll assume that you already know about [STEMCstudio](https://www.stemcstudio.com), and that you are using **Google Chrome** as your browser.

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

WebGL needs a `WebGLRenderingContext` which is associated with an HTML5 Canvas. So we are going to need a `canvas` element. Add the canvas tag as the first child of the `body` tag:

```html
  <body>
    <canvas id='my-canvas'></canvas>
    <script>
```