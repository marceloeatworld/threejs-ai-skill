---
name: threejs
description: >-
  This skill should be used when the user asks about "three.js", "threejs",
  "THREE.", "WebGLRenderer", "WebGPURenderer", "TSL", "Three.js Shading
  Language", "node materials", "MeshStandardMaterial", "BufferGeometry",
  "InstancedMesh", "BatchedMesh", "GLTFLoader", "DRACOLoader", "OrbitControls",
  "three/addons", "three/webgpu", "three/tsl", "import map for three",
  "three.js shaders", "ShaderMaterial", "three.js post-processing",
  "EffectComposer", "three.js shadows", "three.js lights", "three.js
  animation", "AnimationMixer", "three.js raycasting", "picking",
  "three.js performance", "dispose", "three.js WebXR", "compute shaders in
  three.js", or any topic related to building, debugging or optimizing 3D
  scenes on the web with three.js.
version: 0.1.0
---

# three.js Documentation

Reference for three.js, auto-generated from the official docs at https://threejs.org/docs/ and https://threejs.org/manual/.

Everything in `references/` comes from https://github.com/mrdoob/three.js at the latest release tag, updated daily. `references/.docs-version` gives the release (for example `r187`), commit and date.

- `references/api/`: the full API reference, one Markdown file per class (`references/api/Mesh.md`). Unmodified upstream pages. `references/api/INDEX.md` lists every Core and Addon class.
- `references/manual/`: the manual (guides and tutorials), converted from HTML to Markdown. `references/manual/INDEX.md` lists the pages by section.
- `references/llms.txt`: the official instructions for LLMs (import maps, WebGL vs WebGPU, TSL).
- `references/llms-full.txt`: the same instructions plus complete code examples and the full TSL guide (about 8,600 lines; search it, do not read it whole).

## How to Use

1. Identify the topic from the user's question and read the matching file from the tables below.
2. For the exact API of a class (constructor, properties, methods, defaults), read `references/api/<ClassName>.md`. Addon pages have an `## Import` section with the exact import path.
3. **Write modern three.js.** Many examples online are years old. See "Outdated patterns" below before reusing code from memory or the web.
4. Check the user's version (`three` in `package.json`, or the version in the import map). The renderer and TSL APIs change between releases. If it differs from `release` in `references/.docs-version`, check the migration guide (see Live Fetching).
5. Inside API pages, a link like `[Material](Material.html)` points to `references/api/Material.md`. Inside manual pages, a link like `textures.html` points to `references/manual/textures.md`.
6. To find which class owns a method or option, search: `grep -l "### .setPixelRatio" references/api/*.md`.

## Reference Files

### Getting Started

| Topic | File |
|-------|------|
| Installation (npm, import maps, addons, build tools) | **`references/manual/installation.md`** |
| First scene | **`references/manual/creating-a-scene.md`** |
| Fundamentals (renderer, scene, camera, mesh) | **`references/manual/fundamentals.md`** |
| Responsive canvas, pixel ratio | **`references/manual/responsive.md`** |
| Scene graph, parenting, local vs world space | **`references/manual/scenegraph.md`** |
| FAQ | **`references/manual/faq.md`** |
| Tips (screenshots, transparent canvas, preventing context menu) | **`references/manual/tips.md`** |

### Renderers and TSL

| Topic | File |
|-------|------|
| WebGPURenderer: imports, import map, WebGL 2 fallback, migration | **`references/manual/webgpurenderer.md`** |
| WebGPURenderer API | **`references/api/WebGPURenderer.md`**, **`references/api/Renderer.md`** |
| WebGLRenderer API | **`references/api/WebGLRenderer.md`** |
| TSL guide (syntax, node materials, uniforms, compute, storage) | **`references/llms-full.txt`** (search the `# TSL` section) |
| TSL function and constant reference | **`references/api/TSL.md`** |
| Node materials | **`references/api/NodeMaterial.md`**, **`references/api/MeshStandardNodeMaterial.md`**, **`references/api/MeshPhysicalNodeMaterial.md`** |
| Compute shaders | **`references/api/ComputeNode.md`**, and `Compute Stage` in **`references/llms-full.txt`** |
| WebGPU post-processing (pass nodes, TSL effects) | **`references/manual/webgpu-postprocessing.md`** |

### Objects, Geometry, Materials

| Topic | File |
|-------|------|
| Built-in geometries | **`references/manual/primitives.md`** |
| Custom BufferGeometry | **`references/manual/custom-buffergeometry.md`**, **`references/api/BufferGeometry.md`**, **`references/api/BufferAttribute.md`** |
| Materials overview, material comparison | **`references/manual/materials.md`**, **`references/manual/material-table.md`** |
| Textures (loading, filtering, wrapping, repeat) | **`references/manual/textures.md`** |
| Canvas textures | **`references/manual/canvas-textures.md`** |
| Color management, color spaces | **`references/manual/color-management.md`** |
| Transparency and sorting | **`references/manual/transparency.md`** |
| Lines | **`references/manual/drawing-lines.md`** |
| Text | **`references/manual/creating-text.md`** |
| Custom shaders (WebGLRenderer) | **`references/api/ShaderMaterial.md`**, **`references/manual/uniform-types.md`**, **`references/manual/shadertoy.md`** |
| Many objects (merging, instancing) | **`references/manual/optimize-lots-of-objects.md`**, **`references/api/InstancedMesh.md`**, **`references/api/BatchedMesh.md`** |

### Scene, Lights, Cameras

| Topic | File |
|-------|------|
| Lights | **`references/manual/lights.md`** |
| Shadows | **`references/manual/shadows.md`** |
| Cameras | **`references/manual/cameras.md`** |
| Fog | **`references/manual/fog.md`** |
| Backgrounds and skyboxes, environment maps | **`references/manual/backgrounds.md`** |
| Render targets | **`references/manual/rendertargets.md`** |
| Multiple scenes or views on one canvas | **`references/manual/multiple-scenes.md`** |
| Matrices, `matrixAutoUpdate` | **`references/manual/matrix-transformations.md`** |

### Loading and Animation

| Topic | File |
|-------|------|
| Loading 3D models (formats overview) | **`references/manual/loading-3d-models.md`** |
| glTF loading walkthrough | **`references/manual/load-gltf.md`**, **`references/api/GLTFLoader.md`** |
| Draco and KTX2 compression | **`references/api/DRACOLoader.md`**, **`references/api/KTX2Loader.md`** |
| Animation system (mixer, clips, actions) | **`references/manual/animation-system.md`**, **`references/api/AnimationMixer.md`** |
| Timing (delta, elapsed) | **`references/api/Timer.md`** |

### Interaction and Controls

| Topic | File |
|-------|------|
| Picking, raycasting | **`references/manual/picking.md`**, **`references/api/Raycaster.md`** |
| Orbit controls | **`references/api/OrbitControls.md`** |
| Transform gizmo | **`references/api/TransformControls.md`** |
| HTML labels on 3D objects | **`references/manual/align-html-elements-to-3d.md`**, **`references/api/CSS2DRenderer.md`** |
| Billboards | **`references/manual/billboards.md`** |

### Post-processing, Performance, Memory

| Topic | File |
|-------|------|
| Post-processing with WebGLRenderer (EffectComposer) | **`references/manual/how-to-use-post-processing.md`**, **`references/manual/post-processing.md`**, **`references/api/EffectComposer.md`** |
| Render on demand (no constant loop) | **`references/manual/rendering-on-demand.md`** |
| Updating geometry, materials, textures after creation | **`references/manual/how-to-update-things.md`** |
| Disposing objects, freeing GPU memory | **`references/manual/how-to-dispose-of-objects.md`**, **`references/manual/cleanup.md`** |
| OffscreenCanvas and workers | **`references/manual/offscreencanvas.md`** |
| Debugging JavaScript and GLSL | **`references/manual/debugging-javascript.md`**, **`references/manual/debugging-glsl.md`** |

### WebXR and Games

| Topic | File |
|-------|------|
| VR content | **`references/manual/how-to-create-vr-content.md`**, **`references/manual/webxr-basics.md`** |
| XR selection | **`references/manual/webxr-look-to-select.md`**, **`references/manual/webxr-point-to-select.md`** |
| Game structure | **`references/manual/game.md`** |
| Physics engines | **`references/manual/physics.md`** |
| Voxels | **`references/manual/voxel-geometry.md`** |
| Third-party libraries and plugins | **`references/manual/libraries-and-plugins.md`** |

## Live Fetching

`<release>` is `release` in `references/.docs-version`, or the user's version (for example `r187`).

Refresh one API page, or read a page for another release:

```
https://raw.githubusercontent.com/mrdoob/three.js/<release>/docs/pages/<ClassName>.html.md
```

Every API page ends with a `## Source` link to the exact source file, for when the docs are not enough.

Migration guide between releases (breaking changes per version, not stored here):

```
https://github.com/mrdoob/three.js/wiki/Migration-Guide
```

Official examples, the best source of working code for a feature (`webgl_*`, `webgpu_*`, `webxr_*`):

```
https://threejs.org/examples/
https://raw.githubusercontent.com/mrdoob/three.js/<release>/examples/<name>.html
```

## Quick Reference

### Basic scene (WebGLRenderer)

```js
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera( 75, innerWidth / innerHeight, 0.1, 1000 );
camera.position.set( 0, 1, 3 );

const renderer = new THREE.WebGLRenderer( { antialias: true } );
renderer.setPixelRatio( devicePixelRatio );
renderer.setSize( innerWidth, innerHeight );
renderer.setAnimationLoop( animate );
document.body.appendChild( renderer.domElement );

const controls = new OrbitControls( camera, renderer.domElement );
const mesh = new THREE.Mesh( new THREE.BoxGeometry(), new THREE.MeshStandardMaterial( { color: 0x44aa88 } ) );
scene.add( mesh, new THREE.HemisphereLight( 0xffffff, 0x444444, 3 ) );

function animate() {
	controls.update();
	renderer.render( scene, camera );
}

addEventListener( 'resize', () => {
	camera.aspect = innerWidth / innerHeight;
	camera.updateProjectionMatrix();
	renderer.setSize( innerWidth, innerHeight );
} );
```

### WebGPURenderer with a TSL material

```js
import * as THREE from 'three/webgpu';
import { color, positionLocal, sin, time } from 'three/tsl';

const renderer = new THREE.WebGPURenderer( { antialias: true } );
await renderer.init();

const material = new THREE.MeshStandardNodeMaterial();
material.colorNode = color( 0x00ff88 ).mul( sin( time ).mul( 0.5 ).add( 0.5 ) );
material.positionNode = positionLocal.add( positionLocal.normalize().mul( sin( time ).mul( 0.1 ) ) );
```

- With `three/webgpu`, import every core class from `three/webgpu`, not from `three`. Mixing both loads two copies of three.js.
- `WebGPURenderer` falls back to a WebGL 2 backend when WebGPU is not available. Force it with `new THREE.WebGPURenderer( { forceWebGL: true } )`.
- Use node materials (`MeshStandardNodeMaterial`, ...) and TSL with `WebGPURenderer`. `ShaderMaterial`, `onBeforeCompile` and `EffectComposer` are for `WebGLRenderer` only.

### Import map (no build step)

```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@<version>/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@<version>/examples/jsm/"
  }
}
</script>
```

`<version>` is the npm version: release `r187` is `0.187.0`. The import map for `WebGPURenderer` (`three.webgpu.js`, `three.tsl.js`) is in `references/manual/webgpurenderer.md`.

### Outdated patterns

| Outdated | Current |
|----------|---------|
| `<script src=".../three.min.js">`, global `THREE` | ES modules: `import * as THREE from 'three'` with npm or an import map |
| `examples/js/...`, `THREE.OrbitControls` | `import { OrbitControls } from 'three/addons/controls/OrbitControls.js'` |
| `THREE.Geometry`, `faces`, `vertices` | `BufferGeometry` with `BufferAttribute`s |
| `renderer.outputEncoding = THREE.sRGBEncoding` | `renderer.outputColorSpace` (default is already `SRGBColorSpace`); color textures: `texture.colorSpace = THREE.SRGBColorSpace` |
| `requestAnimationFrame( animate )` loop | `renderer.setAnimationLoop( animate )` (required for WebXR) |
| `new THREE.Clock()` | `new THREE.Timer()` and `timer.update()` once per frame (`Clock` is deprecated since r183) |
| `onBeforeCompile` string patching | TSL node materials with `WebGPURenderer` |

### Memory

three.js never frees GPU memory on its own. After removing an object for good, call `dispose()` on its geometry, its materials and their textures. Details: `references/manual/how-to-dispose-of-objects.md`.
