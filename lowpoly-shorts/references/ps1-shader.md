# PS1 look

The look comes from faking the limits of 1995 hardware:

| Effect | How |
|---|---|
| Vertex snapping | snap clip-space position to a coarse grid (half the internal resolution) → polygons wobble |
| Affine textures | multiply UV by `w` in the vertex shader, divide in the fragment shader → textures swim on big surfaces |
| Gouraud light | compute light per vertex, not per pixel |
| Fog | linear fog by view depth |
| 5-bit color + dithering | quantize to 31 levels per channel with a 4×4 Bayer matrix |
| Low resolution | render 540×960, scale up with nearest-neighbor |

## Starter material (works with SkinnedMesh)

```js
import * as THREE from "three";

export const PS1 = {
  snapRes: { value: new THREE.Vector2(270, 480) },
  sunDir: { value: new THREE.Vector3(0.4, 0.8, 0.5).normalize() },
  sunColor: { value: new THREE.Color(1, 0.96, 0.88) },
  ambient: { value: new THREE.Color(0.42, 0.44, 0.5) },
  fogColor: { value: new THREE.Color(0.7, 0.75, 0.8) },
  fogNear: { value: 12 }, fogFar: { value: 60 },
};

const vert = `
#include <common>
#include <skinning_pars_vertex>
uniform vec2 snapRes; uniform vec3 sunDir, sunColor, ambient;
varying vec3 vLight; varying vec2 vUvW; varying float vW; varying float vDepth;
void main(){
  #include <skinbase_vertex>
  #include <beginnormal_vertex>
  #include <skinnormal_vertex>
  #include <begin_vertex>
  #include <skinning_vertex>
  vec4 world = modelMatrix * vec4(transformed, 1.0);
  vec3 n = normalize(mat3(modelMatrix) * objectNormal);
  vLight = ambient + sunColor * max(dot(n, sunDir), 0.0);
  vec4 mv = viewMatrix * world;
  vec4 p = projectionMatrix * mv;
  p.xy = floor(p.xy / p.w * snapRes) / snapRes * p.w;   // vertex snapping
  vUvW = uv * p.w; vW = p.w;                            // affine texture
  vDepth = -mv.z;
  gl_Position = p;
}`;

const frag = `
uniform sampler2D map; uniform vec3 color; uniform vec3 fogColor; uniform float fogNear, fogFar;
varying vec3 vLight; varying vec2 vUvW; varying float vW; varying float vDepth;
float bayer(vec2 p){ int x=int(mod(p.x,4.0)), y=int(mod(p.y,4.0));
  int m[16]=int[16](0,8,2,10,12,4,14,6,3,11,1,9,15,7,13,5); return float(m[y*4+x])/16.0-0.5; }
void main(){
  vec3 c = texture2D(map, vUvW / vW).rgb * color * vLight;
  c = mix(c, fogColor, clamp((vDepth - fogNear) / (fogFar - fogNear), 0.0, 1.0));
  c = floor(c * 31.0 + bayer(gl_FragCoord.xy) + 0.5) / 31.0;  // 5-bit + dither
  gl_FragColor = vec4(c, 1.0);
}`;

export function ps1Material(map, color = 0xffffff) {
  return new THREE.ShaderMaterial({
    uniforms: { ...PS1, map: { value: map }, color: { value: new THREE.Color(color) } },
    vertexShader: vert, fragmentShader: frag,
  });
}
```

Textures: `magFilter = minFilter = THREE.NearestFilter`, no mipmaps, 64–256 px. Replace the material on every mesh after loading a model (`model.traverse(o => o.isMesh && (o.material = ps1Material(o.material.map)))`). For the hero, keep vertex colors for the shirt and project a face texture onto the head.

Later additions that pay off: up to 4 point lights (floodlights, lamps), an `unlit` flag for signs and UI, a `flush` value to make faces turn red, film grain overlay for horror.
