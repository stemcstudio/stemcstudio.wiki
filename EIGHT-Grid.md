A Grid is commonly used as a reference backdrop. The default Grid lies in the xy-plane. If all default parameters were explicitly provided, the construction would appear as follows.
 
```typescript
import { Grid } from 'davinci-eight'

const grid = new Grid(engine, {
  uMin: -1,
  uMax: +1,
  uSegments: 10,
  vMin: -1,
  vMax: +1,
  vSegments: 10,
  aPosition: (u: number, v: number) => u * e1 + v * e2,
  aNormal: (u: number, v: number) => e3,
  aColor: (u: number, v: Number) => EIGHT.Color.gray,
  offset: undefined,
  tilt: undefined,
  k: 1
})
```

It should be apparent from the previous code that the Grid is most generally regarded as a parametric surface with the coordinates being [u, v]. The u coordinate ranges from uMin to uMax and is divided into the specified number of segments, uSegments. This means that there are uSegments + 1 values in the u coordinate. The corresponding statements apply for the v coordinate.

The `aPosition` function is used to provide the position of the surface point in 3D space based upon the 2D [u, v] parameters.

The `k` (simplex) value may be 0, 1, or 2. The default value of 1 creates a grid consisting of lines. The value 0 creates a lattice of points at the line intersections. The value 2 creates a triangular mesh to represent a surface.

When the `k` value is 2 (surface), the `aNormal` property in the constructor should be used to define the surface normals.

The 'davinci-eight' library also provides `GridXY`, `GridYZ`, and `GridZX` as convenient ways to create line grids in the respective planes.

The `aColor` parameter may be used to create a grid whose color varies from place to place.