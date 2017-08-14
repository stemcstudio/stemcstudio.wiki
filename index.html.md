## Overview

The `index.html` file is a critical artifact in your STEMCstudio project. The `index.html` file is the first artifact that is loaded in the output window when you launch your project. 

## Example

The following code shows a typical `index.html` file in a STEMCstudio project.

```html
<!doctype html>
<html>
<head>
  <!-- STYLES-MARKER --> 
  <style>
  /* STYLE-MARKER */
  </style>
  <!-- The (temporary) System shim. Will not be required when all browsers support the System module loader -->
  <script src="https://jspm.io/system@0.19.34.js"></script>
  <!-- SHADERS-MARKER -->
  <!-- SCRIPTS-MARKER -->
</head>
<body>
  <canvas id='canvas'></canvas>
  <script>
  // CODE-MARKER
  </script>
  <script>
  System.defaultJSExtensions = true
  System.import('./script')
  </script>
</body>
</html>
```

## Code Insertion

In STEMCstudio, you get to control where your code should be inserted into the HTML file so that it may be executed. The insertion points are marked by special upper-case comments that are replaced as follows:

<table>
<tr>
<td>STYLES-MARKER</td><td>Dependencies resolved using package.json</td>
</tr>
<tr>
<td>STYLE-MARKER</td><td>style.css</td>
</tr>
<tr>
<td>SHADERS-MARKER</td><td>Files with a glsl extension</td>
</tr>
<tr>
<td>SCRIPTS-MARKER</td><td>Dependencies resolved using package.json</td>
</tr>
<tr>
<td>CODE-MARKER</td><td>Files with a ts extension</td>
</tr>
<tr>
<td>SYSTEM-SHIM-MARKER</td><td>May be used instead of the script tag to obtain the System shim.</td>
</tr>
</table>

### SHADERS-MARKER

If you are not writing WebGL shader programs you can skip this section.

Suppose that you are writing a custom GLSL shader with the filename `vs.glsl` and contents:

```glsl
attribute vec3 aPosition;
attribute vec3 aColor;
uniform mat4 uModel;
uniform mat4 uProjection;
uniform mat4 uView;
varying highp vec4 vColor;

void main(void) {
  gl_Position = uProjection * uView * uModel * vec4(aPosition, 1.0);
  vColor = vec4(aColor, 1.0);
}   
```

This will be inserted as a `script` tag as follows:

```html
<script id='vs' type='x-shader/x-vertex'>
attribute vec3 aPosition;
attribute vec3 aColor;
uniform mat4 uModel;
uniform mat4 uProjection;
uniform mat4 uView;
varying highp vec4 vColor;

void main(void) {
  gl_Position = uProjection * uView * uModel * vec4(aPosition, 1.0);
  vColor = vec4(aColor, 1.0);
}   
</script>
```

Notice that the part of the filename before the prefix becomes the identier of the script tag.

The `type` attribute of the script tag is determined by looking for the `gl_Position` or `gl_FragColor` in the content of the GLSL file. The corresponding type values ae `x-shader/x-vertex` and `x-shader/x-fragment`. These values are merely convention. The `type` attribute exists to prevent the browser from trying to interpret the script tag contents as JavaScript.

### CODE-MARKER

When you write code in STEMCstudio you will often be using the TypeScript language. However, modern web browsers only know how to execute JavaScript code. STEMCstudio ensures that TypeScript source files are transpiled by the TypeScript compiler into JavaScript and wrapped in module loading code called the `System.register` format. The wrapping of the code makes it easy for you to create modules of code.

The script tag

```html
<script src="https://jspm.io/system@0.19.34.js"></script>
```

in the `head` tag loads the `System` loader, instantiating a global variable called `System`.

The script tag

```html
<script>
System.defaultJSExtensions = true
System.import('./script')
</script>
```

in the `body` executes the contents of the `script.ts` file in your project. Notice that the name used in the import has the JavaScript, `js`, extension, but the file in your project has the TypeScript, `ts`, extension. Remember, your TypeScript file is automatically transpiled into JavaScript for you! The statement

```javascript
System.defaultJSExtensions = true
```

allows you to omit the `js` extension when importing internal modules anywhere in your project. 

## Other HTML Files

You may have multiple HTML files in your project. Each file will be considered to be a possible entry-point to an application. For example, some projects define a `tests.html` file as an entry point for running unit tests. STEMCstudio lets you pick which HTML file you would like to load in the output window.

The `index.html` file is considered to be the *default* application for your STEMCstudio project.