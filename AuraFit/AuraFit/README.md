# AuraFit

A local React, TypeScript, Vite, Tailwind CSS and React Three Fiber styling studio. No API keys or remote model files are needed. The mock stylist generates three looks from the occasion, weather, vibe, palette and body ratios. Match scores are illustrative, not predictions or measurements. Garment meshes approximate silhouettes and colors; the app does not simulate fabric, physical fit, or sizing.

## Run locally

Use Node.js 22 and npm. From the project folder:

```sh
npm ci
npm run dev
```

Open the local address printed by Vite in a WebGL-capable browser. Run `npm run build` to type-check and build the project into `dist/`.

## Project map

- `AvatarCanvas.tsx`: procedural mannequin, garment layers, lighting and camera controls.
- `BodyControls.tsx` / `EventSelector.tsx`: avatar and event inputs.
- `OutfitRecommendations.tsx`: outfit cards and wardrobe swaps.
- `styleEngine.ts`: deterministic recommendations and shared types.

## Replace the mannequin with a GLB avatar

Put a licensed, locally exported `.glb` (including a compatible Ready Player Me export, if you have one) under `public/models/`. Load it in `AvatarCanvas.tsx` using Drei's `useGLTF` and replace the procedural `Model` body with the loaded scene. Center the model at the origin, put its feet at y=0, and normalize its height to match the scene or retune the camera targets. Map the existing controls to named morph targets or rig bones; proportions will not transfer automatically without that mapping. Bind separately rigged garment meshes to the same skeleton, or attach rigid accessories to named bones. Map `Piece.color` to cloned garment materials and each layer toggle to mesh visibility. Check for clipping at slider extremes and keep the procedural avatar available as a fallback.
