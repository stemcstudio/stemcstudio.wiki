* Under Construction *

## Overview

An EIGHT `Geometry` is the buffered data that is sent to the graphics pipeline. A `Geometry` is paired with a compatible `Material` in order to process the data. A `Geometry` and a `Material` are usually combined into a single `Mesh` object for convenience.

## Primitive

An EIGHT `Geometry` may be constructed from an EIGHT `Primitive`. This is a very convenient way to construct custom objects. The EIGHT library provides some useful starter `Primitive` builders and functions to merge them into a single `Primitive`.

## Builders

| Builder                 |
| ----------------------- |
| ConicalShellBuilder     |
| CylindricalShellBuilder |
| RingBuilder             |

## Example

The following script creates a `Primitive` from two `Attribute`s and then uses the `geometry` function to obtain a `Geometry`. The `animate` function code shows the interplay between the `Geometry` and `Material` to achieve rendering of the data.

```typescript
const engine = new EIGHT.Engine('canvas')
  .size(500, 500)
  .clearColor(0.1, 0.1, 0.1, 1.0);

const X: EIGHT.Attribute = {
  values: [0, 0, 0, 0.5, 0.5, 0, 0, 0],
  size: 2,
  type: EIGHT.DataType.FLOAT
};

const color: EIGHT.Attribute = {
  values: [1, 0, 0, 0, 1, 0, 0, 0, 1, 1, 0, 0],
  size: 3,
  type: EIGHT.DataType.FLOAT
};

const primitive: EIGHT.Primitive = {
  mode: EIGHT.BeginMode.LINE_STRIP,
  attributes: {}
};
primitive.attributes['X'] = X;
primitive.attributes['color'] = color;

const geometry = engine.geometry(primitive);

const material = engine.material('vs', 'fs');

const T = 4;
const ω = 2 * Math.PI / T;

const stats = new Stats();
document.body.appendChild(stats.dom)

const animate = function(timestamp: number) {
  stats.begin()
  const t = timestamp * 0.001;
  const θ = ω * t;

  engine.clear();
  
  material.use()
  geometry.bind(material)

  // An efficient scenario is to place the following two
  // lines within a loop to redraw the same object with
  // different uniform parameters (e.g. translation, rotation, scale)
  material.uniform('theta', θ)
  geometry.draw(material)

  geometry.unbind(material)
  stats.end();
  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

## Custom Geometry

The `geometry` function call is simply a convenience for creating a `GeometryArrays` or `GeometryElements` instance. For extra flexibility, you may want to extends these classes.

Extending the previous example, you might create a custom `Geometry` class:

```typescript
export default class MyGeometry extends EIGHT.GeometryArrays {
  constructor(primitive: EIGHT.Primitive, contextManager: EIGHT.ContextManager) {
    super(primitive, contextManager)
  }
}
```

Import the new class into the original script and replace the `geometry` function call.

```typescript
import MyGeometry from './MyGeometry'

...

const geometry = new MyGeometry(primitive, engine);
```



