# index.html

# Overview

The `index.html` file is a critical artifact in your STEMCstudio project. The `index.html` file is the first artifact that is loaded in the output window when you launch your project. 

## Example

The following code shows a typical `index.html` file in a STEMCstudio project.

```
<!doctype html>
<html>
<head>
  <style>
  /* STYLE-MARKER */
  </style>
  <!-- SHADERS-MARKER -->
  <!-- SCRIPTS-MARKER -->
  <script src="https://jspm.io/system.js"></script>
</head>
<body>
  <canvas id='canvas'></canvas>
  <script>
  // CODE-MARKER
  </script>
  <script>System.import('./script.js')</script>
</body>
</html>
```

## Code Insertion

In STEMCstudio, you get to control where your code should be inserted into the HTML file so that it may be executed. The insertion points are marked by special upper-case comments that are replaced as follows:

<table>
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
</table>