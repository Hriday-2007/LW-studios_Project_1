# LW Studio — Interactive 3D Architectural Hero

An atmospheric, interactive 3D winter architectural visualization for **LW Studio**, featuring a cedar-and-plaster waterside pavilion suspended above rippling midnight water.

**[Live Demo → lw-studiojapanese-house-olive.vercel.app](https://lw-studiojapanese-house-olive.vercel.app/)**

![LW Studio — Interactive 3D Winter Pavilion](docs/preview.jpg)

---

## Highlights

- **Winter Atmosphere & Real-Time Reflections** — Custom overcast twilight sky dome, planar `Reflector` water shader with multi-directional ripples and Fresnel highlights, and a 3-layer GPU snowfall system that continues drifting while the camera rests.
- **Preserved Architecture & Clear Polish** — Loads `public/models/house.glb` with all original geometry, materials, and proportions intact, enhanced with subtle `MeshPhysicalMaterial` clearcoat polish and restrained warm lantern/shoji bloom.
- **Five Scroll-Triggered Camera Stages** — Smooth 1.42s quintic-eased transitions across *Approach*, *Reflection*, *Roofscape*, *Planimetry*, and *Synthesis* (with the fifth view framed in the right 60% of the desktop viewport). Includes trackpad inertia protection, keyboard navigation (`↑` `↓`, `1`–`5`, `Home`/`End`), and touch swipe support.
- **Localized Wireframe & Architectural Guides** — Hovering the building reveals an organic, noise-feathered icy-cyan wireframe mask paired with projected 3D SVG corner brackets, anchor reticles, and assembly labels.
- **Editorial Typography & Structure Inspection** — Expressive display typography with a single-pass 1.4s letterform hover scan, a transparent `Views` panel, a custom architectural inspection cursor, and an **Explore the Structure** mode to isolate roof, shoji, entry pavilion, and cedar stilt assemblies.

---

## Tech Stack

- **Three.js** (`WebGLRenderer`, `GLTFLoader`, `Reflector`, `EffectComposer`, `UnrealBloomPass`, custom GLSL shaders)
- **Vite** (ES module bundling)
- **Vanilla JavaScript, HTML5 & CSS3**

---

## Local Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build
```
