# THE SAME MOUNTAIN: STYLE BIBLE (locked)

One look from the first greybox to the final build: **1993 hand-drawn cel feel on low-poly shapes.** The web prototype (`the-same-mountain-proto.html`) is the visual reference for every rule below. If Unreal's defaults disagree with this file, this file wins.

## 1. The seven rules (any one broken = the step fails)

1. **No realism.** No PBR-looking surfaces: no roughness variation, no normal maps, no metallic, no specular highlights, no photoscanned textures, no realistic water or foliage.
2. **3 colour bands only.** Light, mid, shadow. Hard edges between them. The band edge is broken up by low-frequency noise so it looks brushed, never a clean mathematical gradient.
3. **Ink outline on everything solid.** Terrain, rocks, trees, character, props. Line width varies along the stroke ("pen pressure"). Outline colour is a dark tint of the scene palette, never pure black.
4. **Painted sky, not a simulated one.** No SkyAtmosphere, no volumetric clouds. A banded gradient dome with hard-edged cloud shapes and layered far-ridge silhouettes.
5. **Banded fog.** Distance fog steps in 5 hard bands, tinted with the horizon colour. No smooth exponential fog.
6. **12 fps character animation.** Poses held and snapped. Camera and gameplay stay at full rate. Cloth, scarf and hair also step at 12 fps.
7. **Hand-lettered UI only.** No boxes, no default engine fonts, no bars. Ink-style lettering with line boil at 12 fps.

## 2. Palettes (one per age, used everywhere in that chapter)

Colours as linear-friendly sRGB hex approximations of the prototype. Tune by eye, but keep the relationships.

| | CHILD: DAWN | ADULT: NOON | ELDER: DUSK |
|---|---|---|---|
| Sky top | #9EC7EB | #2E73D9 | #402E6B |
| Sky mid | #FAD1C2 | #6BB3F2 | #D96B61 |
| Horizon / fog | #FFE0B2 | #CCEBFF | #FFB259 |
| Light colour | warm peach | neutral white | deep amber |
| Shadow tint | soft blue-lilac | cool blue | violet |
| Ink line | #291F33 | #0F1A33 | #331426 |

Same terrain, same trees, same rocks in all three. Only palette, light direction and the sky change. If an asset only looks right in one palette, it is wrong.

## 3. Material system (this is what makes it stay consistent)

- **One master material: `M_Cel_Master`.** Every surface in the game is a Material Instance of it. No exceptions, including third-party and placeholder assets.
- Master inputs: Base colour (light / mid / shadow trio), band thresholds, band noise scale, outline width, outline pressure variation, palette index (0/1/2).
- Palette is driven by one **Material Parameter Collection (`MPC_AgePalette`)** so switching age re-colours the whole world in one call.
- Textures: only **hand-painted, low-resolution, flat-colour or brushed** textures, authored by the director or generated and then repainted. No PBR sets (no roughness, normal, AO maps).
- Terrain uses the same master, with rock / grass / snow resolved by height and slope into 3 flat palettes (as in the prototype).
- Outline: inverted-hull (back-face, expanded along smooth normals) for meshes; post-process edge pass only as a supplement. Keep the pen-pressure variation.

## 4. Lighting and post-process (lock these project settings)

- **One** directional light. Its direction comes from the age palette.
- **Lumen off** (use static ambient from the palette). **No** SSR, SSAO-heavy looks, bloom beyond a faint glow, lens flare, motion blur, film-tone "cinematic" LUTs, or depth of field.
- Allowed post effects: banded fog, soft vignette, film grain (animated at 12 fps), faint paper-colour bleed.
- No ray tracing, no Nanite-dependent realism, no virtual shadow map softness. Shadows are hard-edged and band-quantised.

## 5. Animation and VFX

- Character: pose at 12 fps (quantised animation time). Held poses, not smooth in-betweens.
- Wind, scarf, grass sway, birds: stepped at 12 fps.
- VFX (snow, dust, breath): hand-drawn style sprites, flat colour, limited frames. No realistic particles.

## 6. Ghost notes and UI

- Notes and title cards use hand lettering (placeholder: a handwriting font; final: the director's own lettering).
- Line boil at 12 fps, hand-drawn underline strokes, text shadow in paper colour.
- Stamina is a brush stroke, controls are one fading handwritten line.

## 7. Asset rules (no style drift)

- Any imported mesh gets re-materialed to `M_Cel_Master` on import. Original materials are deleted.
- Meshes are simple, faceted shapes. No sculpted high-poly, no photoscans.
- Every external asset is logged in `ASSETS.md` with licence and a note "re-materialed to cel".
- Character faces stay simple and stylised, with expression coming from held poses.

## 8. How the style is enforced (not just requested)

1. **Golden screenshots.** Three fixed camera positions saved in `/StyleRef/`: (A) valley start with the far peak, (B) mid-ridge climb, (C) character close-up. After every step, capture the same three shots in all three palettes and save them next to the references.
2. **Style audit script.** A Python editor script, run before every commit, that fails if any material in the project is not an instance of `M_Cel_Master`, if any texture has a normal or roughness map assigned, or if Lumen, SSR or motion blur are enabled.
3. **Step gate.** Each step's "definition of done" includes: golden screenshots match the references in band count, outline presence, palette and painted sky. I review them by eye before the next step starts.
4. **No "polish later".** Greybox may be untextured, but it must still use `M_Cel_Master` flat-colour bands and the outline. The look is built first, not last.

## 9. Things that must never appear

Photoreal terrain or rock textures, realistic water, PBR metal or gloss, volumetric god rays, depth of field, motion blur, default Unreal fonts or UMG boxes, smooth-lit gradients on solid objects, a different outline thickness style between assets, and any palette not in section 2.
