# Blender Dining Setup

A dining scene modeled with beveled and smoothed meshes, shaded with a shared 3-pass procedural workflow feeding into a `Principled BSDF`.

<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/056bbbc6-3ac1-4cea-b5ca-ea8e786c0048" />

## Shader Workflow

All materials follow the same base node setup:

```text
Texture Coordinate → Mapping → Noise / Wave Texture
├── Color Ramp + AO (Multiply) → Base Color
├── Color Ramp                 → Roughness
└── Bump                       → Normal
                                   ↓
                            Principled BSDF
```

## Assets

### Timber Table
- **Modeling:** Plank and leg geometry with corner bevels (`Ctrl+B`)
- **Shading:** Stretched Wave Texture walnut grain (`#3B2314` to `#9A6B43`)
- **Details:** Joint ambient occlusion, satin clearcoat, roughness variation, and light micro-bump

### Dining Chairs
- **Modeling:** Framed backs, legs, and seat panels with edge bevels, arranged around the table
- **Shading:** Textured, woven-looking surfaces paired with soft-toned seat inserts

### Pearl Plate
- **Modeling:** Smooth dish form
- **Shading:** Subtle warm-white/ivory noise (`#D8D4CE` to `#F0ECE6`)
- **Details:** Rim and foot AO, glossy clearcoat, and minimal glaze bump

### Mugs (Grey and Purple)
- **Modeling:** Handled cylinders with smooth rims
- **Grey mug:** Stoneware mottling with a satin glaze
- **Purple mug:** Violet tones in the `#8737E7` range, glossy coat, and handle/base AO

### Thermos and Spoons
- **Modeling:** Curved and cylindrical reflective assets
- **Shading:** Metallic and clearcoat response with AO in seams and contact points
- **Lighting:** HDRI environment reflections for clean, readable highlights
