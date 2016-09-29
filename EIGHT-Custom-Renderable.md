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