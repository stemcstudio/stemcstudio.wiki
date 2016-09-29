## Introduction

> Under Construction

Suppose that you want to create your own 3D color cube with each of the faces being a different color. You want the color cube to interact with the `EIGHT` library. You would also like the shape to be parameterized by three vectors, __a__, __b__, and __c__, so that it can represent a parallelepiped. You also want the parameterization to be dynamic so that the visualization can be morphed efficiently when the vectors are changed.

> This object will be useful in demonstrating rotations because the different colored faces will distinguish the attitude. In addition, for Geometric Algebra purposes, it will provide a way to represent bivectors and trivectors. 

In this tutorial, we will show how you can create your own custom 3D objects using `EIGHT`.
I am assuming that you are already familiar with a typical `EIGHT` program.

> From now on, for brevity, I am going to drop the `EIGHT` namespace prefix when I discuss entities in the `EIGHT` namespace. It should be obvious from the context when `Foo` means `EIGHT.Foo`.

## Implementing the `Renderable` interface. 

You want to be able to add your object to the `Scene`, which means that it must implement the `Renderable` interface.

Create a file called `ColorCube.ts` and add the minimum that we need to implement the `Renderable` interface.

```typescript
/**
 * An example of the implementing the minimal contract needed
 * for an object to interact with EIGHT.Scene.
 */
export default class ColorCube implements EIGHT.Renderable {
  name: string
  transparent: boolean
  constructor() {
    console.log("ColorCube constructor()")
  }
  render(ambients: EIGHT.Facet[]): void {
    console.log("ColorCube.render(...)")
  }
}
```

After importing into the main script using...

```typescript
import ColorCube from './ColorCube'
```

you should be able to create an instance of `ColorCube` and add it to the scene:

```typescript
const colorCube = new ColorCube()
scene.add(colorCube)
```

If you now execute the code, you should see (in the consle) a `ColorCube` instance being constructed followed by its `render` method being called many times (each time the animation callback is called in response to requestAnimationFrame).

## Implementing the `ContextConsumer` interface. 

Our `ColorCube` requires access to the `WebGLRenderingContext` so that it can it can interact with the WebGL rendering pipeline. This can be done in many ways, but the `EIGHT` way is to implement the optional methods of the `ContextConsumer` interface. By doing so, the `ColorCube` gets access to the `WebGLRendering` context in a way that takes into account that the context may not always be available.

> Handling context loss in the browser and recovering is really an advanced feature in a graphics library, but it is baked into the core of `EIGHT`.

Add the `contextFree`, `contextGain`, and `contextLoss` methods to the `ColorCube`.  

```typescript
export default class ColorCube implements EIGHT.Renderable {
  name: string
  transparent: boolean
  constructor() {
    console.log("ColorCube constructor()")
  }
  render(ambients: EIGHT.Facet[]): void {
    console.log("ColorCube.render(...)")
  }
  contextFree(contextProvider: EIGHT.ContextProvider): void {
    console.log("ColorCube.contextFree(...)")
  }
  contextGain(contextProvider: EIGHT.ContextProvider): void {
    console.log("ColorCube.contextGain(...)")
  }
  contextLost(): void {
    console.log("ColorCube.contextLost()")
  }
}
```

If you now execute the project you should see (in the console) the lifecycle of the `ColorCube` starting to unfold:

- constructor
- contextGain
- render
- contextFree

## Implementing the `Shareable` interface.

During the operation of a WebGL program, resources may be acquired such buffers, shaders, textures, and programs. If these resources are not freed during a long-running program then there will be a memory leak. These resources will be cleaned up at the end of the browser session, but not during the session. `EIGHT` takes the viewpoint that it should be possible to support long-running programs. `EIGHT` also assumes that resources acquired may be shared in your program. This presents a problem for when it is appropriate to cleanup WebGL resources. `EIGHT` handles this by using an approach called *reference counting*. The interface that declares an object to be a good reference-counted citizen is called `Shareable`.

The following code implements the `addRef` and `release` methods of the `Shareable` interface and correctly handles the caching of the `contextProvider` as a private property. Implement the changes and observe the full lifecycle.

```typescript
export default class ColorCube implements EIGHT.Renderable {
  name: string
  transparent: boolean
  private contextProvider
  private refCount = 0
  constructor() {
    console.log("ColorCube constructor()")
    this.addRef();
  }
  protected destructor(): void {
    console.log("ColorCube destructor()")
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
  render(ambients: EIGHT.Facet[]): void {
    console.log("ColorCube.render(...)")
  }
  addRef(): number {
    console.log("ColorCube.addRef()")
    EIGHT.refChange('color-cube-id', 'ColorCube', +1);
    this.refCount++
    return this.refCount
  }
  release(): number {
    console.log("ColorCube.release()")
    EIGHT.refChange('color-cube-id', 'ColorCube', -1);
    this.refCount--
    if (this.refCount === 0) {
      this.destructor()
    }
    return this.refCount
  }
  contextFree(contextProvider: EIGHT.ContextProvider): void {
    console.log("ColorCube.contextFree(...)")
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
  contextGain(contextProvider: EIGHT.ContextProvider): void {
    console.log("ColorCube.contextGain(...)")
    if (!this.contextProvider) {
    }
    this.contextProvider = exchange(this.contextProvider, contextProvider)
  }
  contextLost(): void {
    console.log("ColorCube.contextLost()")
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
}

function exchange<T extends EIGHT.Shareable>(mine: T, yours: T): T {
    if (mine !== yours) {
        if (yours && yours.addRef) {
            yours.addRef();
        }
        if (mine && mine.release) {
            mine.release();
        }
        return yours;
    }
    else {
        // Keep mine, it's the same as yours anyway.
        return mine;
    }
}
```

The lifecyle should now be...

- constructor
- addRef
- contextGain
- release
- render
- contextFree
- release
- destructor

> You will only see this lifecyle if the cleanup of objects in your main script is observed. This is the subject of the following section.

## Releasing `Shareable` objects in the main script

> A `Shareable` object, upon construction, will have an internal reference count of 1. Each time some other object keeps a reference to that `Shareable` object it should call the `addRef` method which increments the reference count. When that same object no longer needs to keep the reference it calls the `release` method which decrements the reference count. When the reference count on an object falls to zero, it should perform cleanup of any resources it has acquired during its lifetime (because no objects are using it).

Here is how you might modify a typical `EIGHT` program to properly cleanup

```typescript
window.onunload = function() {

    // ...

    engine.stop()
    engine.release()

    colorCube.release()

    scene.release()

    // ...
}
```

> The `EIGHT.refChange` function is a utility for tracking reference count changes. It will report memory leaks or violations of the reference counting protocol.

We now get to the real business of rendering a 3D object. In WebGL, this requires two things.

1. Data that we send to the WebGL pipeline. This is often called the *Geometry*.
2. Shader programs that process the data. This is often called the *Material*.

We'll do the Material part first.

## Providing Material

A `WebGLProgram` is composed of two kinds of sub-programs called shaders.

Create a file called `vs.glsl` and add the following content.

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

This program is called the *vertex shader*. The most important thing that it does is to set the special `gl_Position` variable. The *vertex shader* determines the position of a vertex from the attribute and uniform parameters.

Create a file called `fs.glsl` and add the following content.

```glsl
precision mediump float;
varying highp vec4 vColor;

void main(void) {
  gl_FragColor = vColor;
}
```

This program is called the *fragment shader*. The most important thing that it does is to set the special `gl_FragColor` variable. The *fragment shader* determines the color of a pixel on your screen from the parameters it is given.

We now want to load these shader programs, compile and link them into a `WebGLProgram` and cache the result in the ColorCube.

Here is how we can do that:

```typescript
export default class ColorCube implements EIGHT.Renderable {
  name: string
  transparent: boolean
  private contextManager: EIGHT.ContextManager
  private contextProvider: EIGHT.ContextProvider
  private refCount = 0
  private material: EIGHT.Material
  constructor(contextManager: EIGHT.ContextManager) {
    console.log("ColorCube constructor()")
    this.contextManager = exchange(this.contextManager, contextManager)
    this.addRef();
  }
  protected destructor(): void {
    console.log("ColorCube destructor()")
    this.material = exchange(this.material, void 0)
    this.contextProvider = exchange(this.contextProvider, void 0)
    this.contextManager = exchange(this.contextManager, void 0)
  }
  render(ambients: EIGHT.Facet[]): void {
    console.log("ColorCube.render(...)")
    this.material.use();
  }
  addRef(): number {
    console.log("ColorCube.addRef()")
    EIGHT.refChange('color-cube-id', 'ColorCube', +1);
    this.refCount++
    return this.refCount
  }
  release(): number {
    console.log("ColorCube.release()")
    EIGHT.refChange('color-cube-id', 'ColorCube', -1);
    this.refCount--
    if (this.refCount === 0) {
      this.destructor()
    }
    return this.refCount
  }
  contextFree(contextProvider: EIGHT.ContextProvider): void {
    console.log("ColorCube.contextFree(...)")
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
  contextGain(contextProvider: EIGHT.ContextProvider): void {
    console.log("ColorCube.contextGain(...)")
    if (!this.contextProvider) {
      this.material = new EIGHT.HTMLScriptsMaterial(['vs', 'fs'], document, [], this.contextManager)
    }
    this.contextProvider = exchange(this.contextProvider, contextProvider)
  }
  contextLost(): void {
    console.log("ColorCube.contextLost()")
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
}
```

We're using the `HTMLScriptsMaterial` to load the shader program source from the document.

> In case you are wondering how the `vs.glsl` and `fs.glsl` file contents became part of the document, STEMCstudio does that for you. STEMCstudio will take files with the `glsl` extension and embed their contents in the document as `<script>` tags. If you were coding outside of STEMCstudio then you would either have to embed the GLSL code in the document yourself, or put the GLSL code in strings in your source and load them from there.

You will notice that we have added the `ContextManager` as a parameter to our constructor, so we will need to fix up the main script accordingly:

```typescript
const colorCube = new ColorCube(engine)
scene.add(colorCube)
```

## Providing Geometry

Providing *Geometry* is often the most time consuming part of implementing a 3D object. It normally requires planning and mapping the object to be drawn to the available WebGL primitives. `EIGHT` provides many ways to do this. The method shown here uses a helper class, `GeometryArrays`, to implement a geometry. You might also implement the `Geometry` interface from scratch.

```typescript
/**
 * Coordinates of the cube vertices.
 */
const vertices = [
  [-0.5, -0.5, +0.5],
  [-0.5, +0.5, +0.5],
  [+0.5, +0.5, +0.5],
  [+0.5, -0.5, +0.5],
  [-0.5, -0.5, -0.5],
  [-0.5, +0.5, -0.5],
  [+0.5, +0.5, -0.5],
  [+0.5, -0.5, -0.5],
]

/**
 * Colors used for the faces.
 * Only six of the eight colors are used.
 */
const colors = [
  EIGHT.Color.black,
  EIGHT.Color.red,
  EIGHT.Color.yellow,
  EIGHT.Color.green,
  EIGHT.Color.blue,
  EIGHT.Color.magenta,
  EIGHT.Color.cyan,
  EIGHT.Color.white
]

const aPositions: number[] = []
const aColors: number[] = []

/**
 * Pushes positions and colors into the the aPositions and aColors arrays.
 * A quad call pushes two triangles, making a square face.
 * The dimensionality of each position is 3, but could be changed.
 * The first parameter, a, is used to pick the color of the entire face.
 */
function quad(a: number, b: number, c: number, d: number): void {
  const indices = [a, b, c, a, c, d]
  
  for (let i =0 ; i < indices.length; i++) {
    const vertex: number[] = vertices[indices[i]]
    const dims = vertex.length
    for (let d = 0; d < dims; d++) {
      aPositions.push(vertex[d])
    }
    const color: EIGHT.Color = colors[a]
    aColors.push(color.r)
    aColors.push(color.g)
    aColors.push(color.b)
  }
}

quad(1, 0, 3, 2)
quad(2, 3, 7, 6)
quad(3, 0, 4, 7)
quad(6, 5, 1, 2)
quad(4, 5, 6, 7)
quad(5, 4, 0, 1)

export default class ColorCube implements EIGHT.Renderable {
  name: string
  transparent: boolean
  private contextManager: EIGHT.ContextManager
  private contextProvider: EIGHT.ContextProvider
  private refCount = 0
  private geometry: EIGHT.GeometryArrays
  private material: EIGHT.Material
  constructor(contextManager: EIGHT.ContextManager) {
    console.log("ColorCube constructor()")
    this.contextManager = exchange(this.contextManager, contextManager)
    this.addRef();
  }
  protected destructor(): void {
    console.log("ColorCube destructor()")
    this.geometry = exchange(this.geometry, void 0)
    this.material = exchange(this.material, void 0)
    this.contextProvider = exchange(this.contextProvider, void 0)
    this.contextManager = exchange(this.contextManager, void 0)
  }
  render(ambients: EIGHT.Facet[]): void {
    console.log("ColorCube.render(...)")
    this.material.use();
  }
  addRef(): number {
    console.log("ColorCube.addRef()")
    EIGHT.refChange('color-cube-id', 'ColorCube', +1);
    this.refCount++
    return this.refCount
  }
  release(): number {
    console.log("ColorCube.release()")
    EIGHT.refChange('color-cube-id', 'ColorCube', -1);
    this.refCount--
    if (this.refCount === 0) {
      this.destructor()
    }
    return this.refCount
  }
  contextFree(contextProvider: EIGHT.ContextProvider): void {
    console.log("ColorCube.contextFree(...)")
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
  contextGain(contextProvider: EIGHT.ContextProvider): void {
    console.log("ColorCube.contextGain(...)")
    if (!this.contextProvider) {
      this.geometry = new EIGHT.GeometryArrays(void 0, this.contextManager)
      this.geometry.mode = EIGHT.BeginMode.TRIANGLES
      this.geometry.setAttribute('aPosition', {values: aPositions, size: 3, type: EIGHT.DataType.FLOAT})
      this.geometry.setAttribute('aColor', {values: aColors, size: 3, type: EIGHT.DataType.FLOAT})

      this.material = new EIGHT.HTMLScriptsMaterial(['vs', 'fs'], document, [], this.contextManager)
    }
    this.contextProvider = exchange(this.contextProvider, contextProvider)
  }
  contextLost(): void {
    console.log("ColorCube.contextLost()")
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
}
``` 

## Binding Geometry and Material into a Mesh

Again, there are many ways to complete the `render` method. There is a *dance* that happens between the `Geometry` and the `Material` that is encapsulated in the `Mesh`, so using the `Mesh` utility is a good way to get the job done.

```typescript
export default class ColorCube implements EIGHT.Renderable {
  name: string
  transparent: boolean
  private contextManager: EIGHT.ContextManager
  private contextProvider: EIGHT.ContextProvider
  private refCount = 0
  private geometry: EIGHT.GeometryArrays
  private material: EIGHT.HTMLScriptsMaterial
  private mesh: EIGHT.Mesh<EIGHT.GeometryArrays, EIGHT.HTMLScriptsMaterial>
  constructor(contextManager: EIGHT.ContextManager) {
    this.contextManager = exchange(this.contextManager, contextManager)
    this.addRef();
  }
  protected destructor(): void {
    this.geometry = exchange(this.geometry, void 0)
    this.material = exchange(this.material, void 0)
    this.mesh = exchange(this.mesh, void 0)
    this.contextProvider = exchange(this.contextProvider, void 0)
    this.contextManager = exchange(this.contextManager, void 0)
  }
  render(ambients: EIGHT.Facet[]): void {
    this.mesh.render(ambients)
  }
  addRef(): number {
    EIGHT.refChange('color-cube-id', 'ColorCube', +1);
    this.refCount++
    return this.refCount
  }
  release(): number {
    EIGHT.refChange('color-cube-id', 'ColorCube', -1);
    this.refCount--
    if (this.refCount === 0) {
      this.destructor()
    }
    return this.refCount
  }
  contextFree(contextProvider: EIGHT.ContextProvider): void {
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
  contextGain(contextProvider: EIGHT.ContextProvider): void {
    if (!this.contextProvider) {
      this.geometry = new EIGHT.GeometryArrays(void 0, this.contextManager)
      this.geometry.mode = EIGHT.BeginMode.TRIANGLES
      this.geometry.setAttribute('aPosition', {values: aPositions, size: 3, type: EIGHT.DataType.FLOAT})
      this.geometry.setAttribute('aColor', {values: aColors, size: 3, type: EIGHT.DataType.FLOAT})

      this.material = new EIGHT.HTMLScriptsMaterial(['vs', 'fs'], document, [], this.contextManager)
      
      this.mesh = new EIGHT.Mesh<EIGHT.GeometryArrays, EIGHT.HTMLScriptsMaterial>(this.geometry, this.material, this.contextManager)

    }
    this.contextProvider = exchange(this.contextProvider, contextProvider)
  }
  contextLost(): void {
    this.contextProvider = exchange(this.contextProvider, void 0)
  }
}
```

## Cleaning Up

At this point you may have noticed that the `geometry` and `material` references in the `ColorCube` are redundant now that we have a `mesh` property. So `geometry` and `material` can be converted into local variables.

```typescript
export default class ColorCube implements EIGHT.Renderable {
  name: string
  transparent: boolean
  private contextManager: EIGHT.ContextManager
  private refCount = 0
  private mesh: EIGHT.Mesh<EIGHT.GeometryArrays, EIGHT.HTMLScriptsMaterial>
  constructor(contextManager: EIGHT.ContextManager) {
    this.contextManager = exchange(this.contextManager, contextManager)
    this.addRef();
  }
  protected destructor(): void {
    this.mesh = exchange(this.mesh, void 0)
    this.contextManager = exchange(this.contextManager, void 0)
  }
  render(ambients: EIGHT.Facet[]): void {
    this.mesh.render(ambients)
  }
  addRef(): number {
    EIGHT.refChange('color-cube-id', 'ColorCube', +1);
    this.refCount++
    return this.refCount
  }
  release(): number {
    EIGHT.refChange('color-cube-id', 'ColorCube', -1);
    this.refCount--
    if (this.refCount === 0) {
      this.destructor()
    }
    return this.refCount
  }
  contextFree(contextProvider: EIGHT.ContextProvider): void {
    this.mesh = exchange(this.mesh, void 0)
  }
  contextGain(contextProvider: EIGHT.ContextProvider): void {
    if (!this.mesh) {
      const geometry = new EIGHT.GeometryArrays(void 0, this.contextManager)

      geometry.mode = EIGHT.BeginMode.TRIANGLES
      geometry.setAttribute('aPosition', {values: aPositions, size: 3, type: EIGHT.DataType.FLOAT})
      geometry.setAttribute('aColor', {values: aColors, size: 3, type: EIGHT.DataType.FLOAT})

      const material = new EIGHT.HTMLScriptsMaterial(['vs', 'fs'], document, [], this.contextManager)
      
      this.mesh = new EIGHT.Mesh<EIGHT.GeometryArrays, EIGHT.HTMLScriptsMaterial>(geometry, material, this.contextManager)

      geometry.release()
      material.release()
    }
  }
  contextLost(): void {
    this.mesh = exchange(this.mesh, void 0)
  }
}
```

## Solution

[Working Solution](https://www.stemcstudio.com/#/gists/c69d841fd4d98ba691d7205d146ac036)

## Parameterizing the edges to make a Parallelepiped

We'd like to be able to do something like the following to alter the vector description of the edges of the parallelepiped:

```typescript
parallelepiped.a = e1
parallelepiped.b = e1 + e2
parallelepiped.c = e3 * 0.05
```

This would then change the appearance dynamically, but in an efficient way that would not require refreshing WebGL buffers. All of the work takes place in the vertex shader program.

Modify the  `vs.glsl` *vertex shader*  as follows.

```glsl
attribute vec3 aCoords;
attribute vec3 aColor;
uniform vec3 a;
uniform vec3 b;
uniform vec3 c;
uniform mat4 uModel;
uniform mat4 uProjection;
uniform mat4 uView;
varying highp vec4 vColor;

void main(void) {
  vec3 X = aCoords.x * a + aCoords.y * b + aCoords.z * c;
  gl_Position = uProjection * uView * uModel * vec4(X, 1.0);
  vColor = vec4(aColor, 1.0);
}   
```

The change from the vertex shader for the cube is that we are now treating the aCoords attribute as a set of parameters rather than as position coordinates. We have added uniform variable parameters for our vectors, __a__, __b__, and __c__. We compute the actual position of a vertex by combining the parameters with the vectors.

To complete the change, rename the file `ColorCube.ts` to `Parallelepiped.ts` and define the properties for the vectors.

```typescript
/**
 * Coordinates of the cube vertices.
 */
const vertices = [
  [-0.5, -0.5, +0.5],
  [-0.5, +0.5, +0.5],
  [+0.5, +0.5, +0.5],
  [+0.5, -0.5, +0.5],
  [-0.5, -0.5, -0.5],
  [-0.5, +0.5, -0.5],
  [+0.5, +0.5, -0.5],
  [+0.5, -0.5, -0.5],
]

/**
 * Colors used for the faces.
 * Only six of the eight colors are used.
 */
const colors = [
  EIGHT.Color.black,
  EIGHT.Color.red,
  EIGHT.Color.yellow,
  EIGHT.Color.green,
  EIGHT.Color.blue,
  EIGHT.Color.magenta,
  EIGHT.Color.cyan,
  EIGHT.Color.white
]

const aCoords: number[] = []
const aColors: number[] = []

const ID = 'parallelepiped'
const NAME = 'Parallelepiped';

/**
 * Pushes positions and colors into the the aPositions and aColors arrays.
 * A quad call pushes two triangles, making a square face.
 * The dimensionality of each position is 3, but could be changed.
 * The first parameter, a, is used to pick the color of the entire face.
 */
function quad(a: number, b: number, c: number, d: number): void {
  const indices = [a, b, c, a, c, d]
  
  for (let i =0 ; i < indices.length; i++) {
    const vertex: number[] = vertices[indices[i]]
    const dims = vertex.length
    for (let d = 0; d < dims; d++) {
      aCoords.push(vertex[d])
    }
    const color: EIGHT.Color = colors[a]
    aColors.push(color.r)
    aColors.push(color.g)
    aColors.push(color.b)
  }
}

quad(1, 0, 3, 2)
quad(2, 3, 7, 6)
quad(3, 0, 4, 7)
quad(6, 5, 1, 2)
quad(4, 5, 6, 7)
quad(5, 4, 0, 1)

export default class Parallelepiped implements EIGHT.Renderable {
  public name: string
  public transparent = false
  public a: EIGHT.Geometric3 = EIGHT.Geometric3.e1().clone()
  public b: EIGHT.Geometric3 = EIGHT.Geometric3.e2().clone()
  public c: EIGHT.Geometric3 = EIGHT.Geometric3.e3().clone()
  private contextManager: EIGHT.ContextManager
  private refCount = 0
  private mesh: EIGHT.Mesh<EIGHT.GeometryArrays, EIGHT.HTMLScriptsMaterial>
  constructor(contextManager: EIGHT.ContextManager) {
    this.contextManager = exchange(this.contextManager, contextManager)
    this.addRef()
  }
  protected destructor(): void {
    this.mesh = exchange(this.mesh, void 0)
    this.contextManager = exchange(this.contextManager, void 0)
  }
  render(ambients: EIGHT.Facet[]): void {
    const material = this.mesh.material;
    material.use()
    material.getUniform('a').uniform3f(this.a.x, this.a.y, this.a.z)
    material.getUniform('b').uniform3f(this.b.x, this.b.y, this.b.z)
    material.getUniform('c').uniform3f(this.c.x, this.c.y, this.c.z)
    material.release()
    this.mesh.render(ambients)
  }
  addRef(): number {
    EIGHT.refChange(ID, NAME, +1)
    this.refCount++
    return this.refCount
  }
  release(): number {
    EIGHT.refChange(ID, NAME, -1)
    this.refCount--
    if (this.refCount === 0) {
      this.destructor()
    }
    return this.refCount
  }
  contextFree(contextProvider: EIGHT.ContextProvider): void {
    this.mesh = exchange(this.mesh, void 0)
  }
  contextGain(contextProvider: EIGHT.ContextProvider): void {
    if (!this.mesh) {
      const geometry = new EIGHT.GeometryArrays(void 0, this.contextManager)

      geometry.mode = EIGHT.BeginMode.TRIANGLES
      geometry.setAttribute('aCoords', {values: aCoords, size: 3, type: EIGHT.DataType.FLOAT})
      geometry.setAttribute('aColor', {values: aColors, size: 3, type: EIGHT.DataType.FLOAT})

      const material = new EIGHT.HTMLScriptsMaterial(['vs', 'fs'], document, [], this.contextManager)
      
      this.mesh = new EIGHT.Mesh<EIGHT.GeometryArrays, EIGHT.HTMLScriptsMaterial>(geometry, material, this.contextManager)

      geometry.release()
      material.release()
    }
  }
  contextLost(): void {
    this.mesh = exchange(this.mesh, void 0)
  }
}
```  
