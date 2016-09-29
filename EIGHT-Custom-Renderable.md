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
