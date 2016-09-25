## Overview

The `GeoCAS` library provides a multivector type for Geometric Algebra that is parameterized by the field type and supports arbitrary metrics. By having a parameterized field, the `Multivector<T>` type can be used for different kinds of numeric and symbolic computation. By having a configurable metric, the geometry of different kinds of spaces of different dimension may be computed.

### Example: An algebra for Euclidean 3D space:

```typescript
const G3 = GeoCAS.algebra([1, 1, 1], new GeoCAS.NumberFieldAdapter())

export const zero = G3.zero;
export const one = G3.one;
export const e1 = G3.unit(0);
export const e2 = G3.unit(1);
export const e3 = G3.unit(2);
```
> The most simple parameterization is to use `number` for the `T` parameter. This requires using an appropriate adapter for the `number` field. `GeoCAS` conveniently provides the `NumberFieldAdapter` class for this purpose.

### Computing

The `Multivector` type supports *Operator Overloading* in STEMCstudio through its special *dunder* (double underscore) methods. It also provides ordinary methods appropriate to general multivectors. 

### Projecting out Coordinates

When using `Multivector` with Computer Graphics software, the time will come when you need to project out coordinates of the `Multivector` in some basis in order to interface to the software. This can be done using the `scp` (scalar product) method of the `Multivector`, followed by accessing the scalar coordinate as the field value, `T`.

The following example determines the Cartesian (x, y, z) coordinates of a vector: 


```typescript
/**
 * Updates a mutable VectorE3 from a Multivector<number>.
 */
export function setVectorE3(target: EIGHT.VectorE3, source: GeoCAS.Multivector<number>): void {
  target.x = source.scp(e1).scalarCoordinate()
  target.y = source.scp(e2).scalarCoordinate()
  target.z = source.scp(e3).scalarCoordinate()
}
```

This function may be used as follows:

```typescript
const camera = new EIGHT.PerspectiveCamera()
setVectorE3(camera.eye, 3 * e3)
```

In the `EIGHT` library, a `SpinorE3` is used to describe rotors. The components are found as follows: 

```typescript
/**
 * Updates a mutable SpinorE3 from a Multivector<number>.
 */
export function setSpinorE3(target: EIGHT.SpinorE3, source: GeoCAS.Multivector<number>): void {
  target.a = source.scp(one).scalarCoordinate();
  target.zx = source.scp(e1 ^ e3).scalarCoordinate()
  target.xy = source.scp(e2 ^ e1).scalarCoordinate()
  target.yz = source.scp(e3 ^ e2).scalarCoordinate()
}
```

> Notice how the reversed bivector is the argument for the scalar product in each case.

This function may be used as follows:

```typescript
const box = new EIGHT.Box({color: EIGHT.Color.green})

/**
 * The bivector for the rotation.
 */
const B = e3 ^ e1;

/**
 *
 */
const θ = timestamp * 0.001;

setSpinorE3(box.R, exp(-B * θ / 2))
```

> Note: It's OK to use `number` as the type for the rotation angle because we are using an algebra in which the `T` parameter is `number`! In general, Operator Overloading treats a field value type not wrapped in a `Multivector` as a scalar.

### Customizing Basis Labels

If you would like to customize the labels for the basis vectors to be different from the standard 'e1', 'e2', ..., then provide the labels as the last parameter in the `algebra` generation function. The provided labels must be an array of strings, `string[]`, with the same number of entries as the dimensionality of the vector space. 

```typescript
const G3 = GeoCAS.algebra([1, 1, 1], new GeoCAS.NumberFieldAdapter(), ['i','j','k'])
```
### Customizing the Metric.

The first argument to the `algebra` function is the metric. The type of this parameter is either `number`, `number[]`, or `Metric<T>`. When a single `number` is used, it indicates the dimensionality of the vector space which is assumed to be Euclidean with a canonical (orthonormal) basis. When a `number[]` is used, it indicates the signature (diagonal elements) of the metric. When the type is an implementation of `Metric<T>`, non-orthogonal metrics are possible. 

### Field Parameters and the `FieldAdapter<T>` type

`GeoCAS` provides several other field adapters (`FieldAdapter<T>` type)

- NumberFieldAdapter
- ComplexFieldAdapter
- SymbolicFieldAdapter (under construction)
