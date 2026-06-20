# DESIGN.MD & TECHNICAL FOUNDATION
**Document Class:** Absolute Ground Truth
**Domain:** Ultra-Luxury 3D Web Paradigm

## SECTION 1: VISUAL DNA — Liquid Glass

### 1.1 Material Physics
- Refractive Index: 1.15 (uRefractiveIndex in GLSL)
- Backdrop Blur: 24px multi-pass Gaussian
- Max Displacement: 0.08 vector length
- UV Displacement: uv_displaced = uv_source + (N.xy * 0.08 * (1.0 - T.z))

### 1.2 Borders
- Outer stroke: 1.2px, high-opacity white
- Inner stroke: 0.5px, rgba(0, 0, 0, 0.95)
- Corner radius: 16–20px (Golden Ratio derived)

### 1.3 Color Palette (LOCKED)
- Page background: #1a1a1a
- Deep void behind glass: #08080A
- Imperial Gold: #C5A880
- Glass Frost White: #F8F9FA
- Gold ambient (lighting): rgba(182, 141, 64, 0.15)

### 1.4 Lighting
- Phong model
- 0.25 Hz micro-glow on gold ambient vectors
- Specular intensity: 1.4 (requires UnrealBloomPass to avoid clipping)
- Roughness: 0.15

### 1.5 Typography
- H1/H2 serif: Fraunces, variable weight
- Body: Inter, variable
- Micro-caps / technical: JetBrains Mono, 11px, +0.25em tracking

## SECTION 2: 3D ARCHITECTURE

### 2.1 Stack (LOCKED)
- React Three Fiber 9 + Three.js r170+
- drei: ScrollControls, useScroll, AdaptiveDpr, PerformanceMonitor
- Lenis: smooth scroll foundation { lerp: 0.1, smoothWheel: true, syncTouch: true }
- react-kino: DOM-ONLY (text reveals, marquees). NEVER use react-kino for 3D camera.
- Post-processing: UnrealBloomPass, DepthOfField, SMAA/FXAA

### 2.2 Camera
- Catmull-Rom spline, tension τ = 0.5
- Look-ahead vector ε = 0.001
- drei ScrollControls: 6 pages, 0.15 damping

### 2.3 Performance Tiers
- Ultra desktop: 120 fps, <100 draw calls, real-time refraction, 8× MSAA
- Standard desktop: 60 fps, <80 draw calls, FXAA, real-time refraction
- Mobile: 60 fps, <40 draw calls, SVG/CSS filter fallback (no WebGL refraction)

### 2.4 Telemetry
- Mesh rotation broadcast: 6.7 Hz, skip if Δ < 5°
- Cursor broadcast: 6.7 Hz, skip if Δ < 3px

## SECTION 3: NON-NEGOTIABLES

1. Never edit ~/.gemini/config/mcp_config.json by hand. Use Antigravity UI.
2. Never use react-kino for 3D objects.
3. Never use Remotion for scroll (it's for video rendering).
4. Use Capacitor 8 for mobile, NOT React Native.
5. All 3D assets must be Draco-compressed .glb with KTX2 textures.
6. Background colors are locked. Do not change #1a1a1a or #08080A.
