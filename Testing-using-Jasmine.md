## Overview

Automated testing at various levels is an important feature of software projects. It can be used as both an assurance that the software is functioning correctly as well as the basis of a methodology for development. These methodologies are variously called Test Driven Development (TDD) or Behavior Driven Development (BDD) depending upon how the tests are written and what they test. In the context of STEMCstudio, automated tests can also provide a rubrik for student learning.

## How it Works

You write a *specification* that describes how you code should work. This specification is usually written using a framework (e.g. Jasmine, Mocha, ...) that provides a convenient way to express your tests. Some form of *test runner* is then used to execute your tests and report the results.

## Recipie

Suppose you have a simple `Vector` class that you want to test in a file called `vector.ts`.

```typescript
export class Vector {
    constructor(public x: number, public y: number) {
    }
    get magnitude(): number {
        return Math.sqrt(this.x * this.x + this.y * this.y)
    }
}
```

You would write some Jasmine tests and, by convention, put them in a companion file called `vector.spec.ts`:

```typescript
import { Vector } from './vector'

export function vectorSpec() {
    describe("constructor", function() {
        it("should initialize coordinates", function() {
            const v = new Vector(2, 3)
            expect(v).toBeDefined()
            expect(v.x).toBe(2)
            expect(v.y).toBe(3)
        })
    })
    describe("magnitude (3, 4)", function() {
        it("should be 5", function() {
            const v = new Vector(3, 4)
            expect(v.magnitude).toBe(5)
        })
    })
    describe("magnitude (5, 12)", function() {
        it("should be 13", function() {
            pending("Demonstration of how to mark a specification as pending.")
            const v = new Vector(5, 12)
            expect(v.magnitude).toBe(13)
        })
    })
}
```

Notice how this file pulls in the `Vector` class as a named export from the `./vector` module. There is no need to import Jasmine. Jasmine is available in the global scope providing you have selected it as a dependency in your project `Settings` dialog. Notice also that this file exports a `vectorSpec` function that is going to be called by the *test runner*.

You now need a way to execute your tests, a *test runner*. In STEMCstudio we keep this really simple by making a new application in the same STEMCstudio project.

Create an HTML file called `tests.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- STYLES-MARKER -->
    <style>
    /* STYLE-MARKER */
    </style>
    <script src='https://jspm.io/system@0.19.34.js'></script>
    <!-- SHADERS-MARKER -->
    <!-- SCRIPTS-MARKER -->
  </head>
  <body>
    <script>
    // CODE-MARKER
    </script>
    <script>
    System.defaultJSExtensions = true
    System.import('./tests')
    </script>
  </body>
</html>
```

The only real difference between this file and your typical `index.html` is that it loads and bootstraps a different script file (`tests.ts` which is transpiled to `tests.js`).

The `tests.ts` is your testing harness. It contains some incantations that I won't explain here and are best understood, IMHO, by digging into the Jasmine code. 

```typescript
import { vectorSpec } from './vector.spec'

window['jasmine'] = jasmineRequire.core(jasmineRequire)

jasmineRequire.html(window['jasmine'])

const env = jasmine.getEnv()

const jasmineInterface = jasmineRequire.interface(window['jasmine'], env)

extend(window, jasmineInterface)

const htmlReporter = new jasmine.HtmlReporter({
  env: env,
  getContainer: function() { return document.body },
  createElement: function() { return document.createElement.apply(document, arguments) },
  createTextNode: function() { return document.createTextNode.apply(document, arguments) },
  timer: new jasmine.Timer()
})

env.addReporter(htmlReporter)

DomReady.ready(function() {
  htmlReporter.initialize()
  describe("Vector", vectorSpec)
  env.execute()
})

/*
 * Helper function for extending the properties on objects.
 */
export default function extend<T>(destination: T, source: any): T {
    for (const property in source) {
        if (source.hasOwnProperty(property)) {
            (<any>destination)[property] = source[property]
        }
    }
    return destination
}
```

Most of this file is boilerplate that never changes. The only customization points are the imports at the top and the `describe("Vector", vectorSpec);` line. If you want to test other modules, simply import the appropriate specification file at the top and add an appropriate `describe("Foo", fooSpec)` call.

Be sure to include `DomReady` as a dependency in the `Settings` dialog for your project.

Once you have added the `tests.html` file, you will be able to select it in the toolbar and execute your tests.

