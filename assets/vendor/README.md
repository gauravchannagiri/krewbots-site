# assets/vendor/: local copies of the 3D and motion libraries

Nothing here is loaded until a page asks for it. Every file was copied from the official npm
package named below, so the site needs no build step, no npm and nothing from other sites.
How to choose and use each one: `.claude/skills/3d-web-toolkit/SKILL.md`.

| Folder | Package and version | Licence | Size | Load it as |
| --- | --- | --- | --- | --- |
| `three/` | three 0.187.0 (`three.module.js` + `three.core.js`, plus OrbitControls, GLTFLoader and the two utils GLTFLoader needs) | MIT | 2.3 MB raw, about 420 KB gzipped | ES module, via the import map below |
| `postprocessing/` | postprocessing 6.39.6 (`build/index.js`) | Zlib | 620 KB raw, about 155 KB gzipped | ES module, needs `three` in the import map |
| `ogl/` | ogl 1.0.11 (`src/`) | Unlicense | 500 KB of source, you import only what you use | ES module: `./assets/vendor/ogl/index.js` |
| `gsap/` | gsap 3.15.1 (`gsap.min.js`, `ScrollTrigger.min.js`) | GreenSock standard no-charge licence | 116 KB | classic `<script defer>`, gives `window.gsap` and `window.ScrollTrigger` |
| `lenis.min.js` | lenis 1.1.20 (already here, loaded by `launch.html`) | MIT | 14 KB | classic `<script>`, gives `window.Lenis` |
| `motion/` | motion 15.0.2 (`dist/motion.js`) | MIT | 207 KB | classic `<script defer>`, gives `window.Motion` |

Not here on purpose: React Three Fiber, drei and react-spline need React. The Spline viewer is not
open source and ships 30+ files and wasm, so a Spline scene is exported as video or image, or
embedded only with the owner's yes (it loads from Spline's servers).

## Import map for the ES modules

Put this in the page `<head>` before any `<script type="module">` (paths relative to the page;
use `/assets/vendor/...` from pages in subfolders):

```html
<script type="importmap">
{ "imports": {
  "three": "./assets/vendor/three/three.module.js",
  "three/addons/": "./assets/vendor/three/addons/",
  "postprocessing": "./assets/vendor/postprocessing/postprocessing.js",
  "ogl": "./assets/vendor/ogl/index.js"
} }
</script>
```

## Updating

`npm pack <name>@<version>` in a scratch folder, copy the same files over, update this table.
