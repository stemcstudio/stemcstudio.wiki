# Using External JavaScript from STEMCstudio

## Overview

Suppose that your favorite JavaScript Library is on a Content Delivery Network (CDN). You would like to use it in STEMCstudio but it has no type information. What to do?

## How to use JavaScript from a CDN in STEMCstudio

Let's suppose that we are using a CDN such as [cdnjs](https://cdnjs.com). I decide that I want to use the *3DMol* library. I find that the URL for the JavaScript is `https://cdnjs.cloudflare.com/ajax/libs/3Dmol/1.0.6/3Dmol-min.js`.

So the first thing that I do is add that to my `index.html`.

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
    <script src='https://cdnjs.cloudflare.com/ajax/libs/3Dmol/1.0.6/3Dmol-min.js'></script>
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

The [Creating the 3DMol instance](http://3dmol.csb.pitt.edu/doc/tutorial-code.html) tutorial tells me that I also need to create a container tag in the HTML document to hold the visualization:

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
    <script src='https://cdnjs.cloudflare.com/ajax/libs/3Dmol/1.0.6/3Dmol-min.js'></script>
  </head>
  <body>
    <div id="container-01" class="mol-container"></div>
    <script>
    // CODE-MARKER
    </script>
    <script>
        System.import('./index.js')
    </script>
  </body>
</html>
```

The tutorial would also like me to style the `mol-container` class and suggests I can do this in CSS or using an inline style. STEMCstudio supports CSS so I keep things tidy and put the styling there:

```css
body {
    background-color: white;
}

.mol-container {
  width: 60%;
  height: 400px;
  position: relative;
}  
```

The remaining part of the tutorial wants us to use the following JavaScript code 

```javascript
let element = $('#container-01');
let config = { backgroundColor: 'orange' };
let viewer = $3Dmol.createViewer( element, config );
viewer.addSphere({ radius: 10, color: 'green' });
viewer.zoomTo();
viewer.render();
viewer.zoom(0.8, 2000);
```

So we paste the previous code in `index.ts` and STEMCstudio tells that we have two errors:

1. Cannot find name `$`.
2. Cannot find name `$3Dmol`.

We recognize that the first error is because the global `$` symbol refers to the JQuery library. An easy way to fix that is to go to the Settings (cogwheel icon) for our project and establish JQuery as a dependency (because JQuery is distributed with STEMCstudio). We could do the same thing by finding JQuery on a CDN.

We still have the second error because STEMCstudio does not have any type information for the `3DMol` library. We will rectify this situation in a moment. However, first realize that the `3DMol` library is already available because we added a `script` tag to our `HTML` file with a URL pointing to the appropropriate CDN location. So in theory, the program should execute despite the error. 

Try *Launch Program* and verify that it does actually work!

## How to get type information

It works, but the lack of type information in the `index.ts` editor causes an annoying error and there is no type-checking or context-sensitive help. To fix this we need to either find or define a TypeScript definition file `d.ts` for the `3DMol` library.

Sadly, in this case, a search for *3DMol TypeScript d.ts* comes up empty so we must write our own.

## Creating a d.ts file.

To be consistent with the CDN, we decide to name our TypeScript definitions file for the `3DMol` library as `3DMol.d.ts`, and we start by putting the following code inside it:

```typescript
declare module $3Dmol {
  function createViewer();
}
```

We now observe that the error in the `index.ts` file has changed to *Supplied parameters fo not match any signature of call target.* This is a good sign! We tweak our `3DMol.d.ts` file a little...

```typescript
declare module $3Dmol {
  function createViewer(element, config);
}
```

and the error has gone from the `index.ts` file.

## A minimal d.ts file for this example.

The error has gone, but the editor is still not giving us much content assistance. For example, hovering the mouse over the `viewer` variable gives `let viewer: any`. We need to complete the `3DMol.d.ts` file. I make a few more changes to get things going:


```typescript
declare module $3Dmol {
  interface GLViewer {
    addSphere(options: {radius: number; color: string});
    render();
    zoom(a: number, b: number)
    zoomTo();
  }
  function createViewer(element, config): GLViewer;
}
```

We now have rudimantary content assist in the `index.ts` file (try hovering over various parts of the code, and/or pretend to start a new method call on the `viewer` to see if completions work).

## Completing the d.ts file

Completing the `d.ts` file can be done in a number of ways. By following tutorials or examples we can complete the typings *by example*. Another way to work is by having knowledge of the JavaScript source code. However, it should be noted that the `d.ts` file need not conform to or expose every implementation detail and so the way that you define your `d.ts` file could be appropriate for usage of the library.

The [TypeScript](https://www.typescriptlang.org/) website also has comprehensive information on how to create a `d.ts` file.

I'm going to use the 3DMol Documentation to fill out some of the typings.

## Credit for 3DMol.js

Nicholas Rego and David Koes

3Dmol.js: molecular visualization with WebGL

Bioinformatics (2015) 31 (8): 1322-1324 

doi:10.1093/bioinformatics/btu829

