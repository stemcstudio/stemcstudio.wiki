## Overview

The WebGL graphics pipeline is programmable. To make use of it you have to provide four things.

1. Buffered *data* that is sent to the pipeline either through a `drawArrays(...)` or `drawElements()` call on the `WebGLRenderingContext`. This data provides the `attribute` values to a graphics program.
2. `uniform` parameter values that are the same for the duration of the draw calls. 
3. A *vertex shader program* whose main job is to compute a `gl_Position` value from `attribute` values. The `gl_Position` represents the position of a vertex.
4. A *fragment shader program* whose main job is to compute a `gl_FragColor` value representing the color of a pixel.

## Material

The *shader programs* are written in a language called *GLSL* which is similar to `C`. The EIGHT library simplifies the compilation and linking of the vertex and fragment *shader programs*. EIGHT can bundle the source code for the shader programs into a `Material` instance that is a convenient wrapper around a `WebGLProgram`.

## Editing Shader Programs in STEMCstudio

It is not uncommon in WebGL programming to see shader programms embedded in HTML script tags. This approach may be used in STEMCstudio but there is a better way. STEMCstudio allow a GLSL shader program to be edited in its own file with a `.glsl` extension. When the STEMCstudio program is launched, the contents of any fragment shaders are embedded in the HTML file with surrounding script tags for each GLSL file. The name of the GLSL file, without the extension, is used to provide the `id` attribute of the script tag.

## Creating a Material from source or script identifiers.

EIGHT provides the convenience function `material` for creating a `Material` from script identifiers.

For example, suppose you have fragment shader and vertex shader files called `vs.glsl` and `fs.glsl` respectively. The following call will construct a `Material` instance. 

```typescript
const material = engine.material('vs', 'fs');
```

The previous `material` call is equivalent to the following construction.

```typescript
const material = new EIGHT.HTMLScriptsMaterial(['vs','fs'], document, [], engine)
```

If you want to generate your own fragment source, the `EIGHT.ShaderMaterial` class my be helpful.

