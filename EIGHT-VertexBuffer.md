## Overview

A `VertexBuffer` is an EIGHT wrapper around a `WebGLBuffer`. Using EIGHT at this level is only a small step up from the WebGL API itself. Working at this level is good for WebGL prototyping or for making the fundamentals of WebGL clear without having to create lots of boilerplate code.

This sample demonstrates shader programming and the use of the EIGHT *fluent* API for rapid prototyping. The sample draws a rotating triangle in the xy-plane with vertices (0,0), (1,0), (0,1).

The working sample can be found in the *STEMC arXiv* by searching for *EIGHT VertexBuffer*. 

## index.ts

```typescript
const engine = new EIGHT.Engine('canvas')
  .size(500, 500)
  .clearColor(0.1, 0.1, 0.1, 1.0);

const vbo = engine.array(new Float32Array([0, 0, 0, 1, 1, 0, 0, 0]), EIGHT.Usage.STATIC_DRAW);
const material = new EIGHT.HTMLScriptsMaterial(['vs', 'fs'], document, [], engine);

const T = 4;
const ω = 2 * Math.PI / T;

const animate = function(timestamp: number) {

  const t = timestamp * 0.001;
  const θ = ω * t;

  engine.clear();
  
  material.use()
    .attrib('X', vbo, 2)
    .uniform('theta', θ)
    .drawArrays(EIGHT.BeginMode.LINE_STRIP, 0, 4);

  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

## vs.glsl

```glsl
attribute vec2 X;
uniform float theta;

void main(void) {
  float x = cos(theta) * X.x + sin(theta) * X.y;
  float y = cos(theta) * X.y - sin(theta) * X.x;
  gl_Position = vec4(x, y, 0.0, 1.0);
}
```

## fs.glsl

```glsl
void main(void) {
  gl_FragColor = vec4(1.0, 1.0, 1.0, 1.0);
}
```
