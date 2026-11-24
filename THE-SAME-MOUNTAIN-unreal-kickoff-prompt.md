# THE SAME MOUNTAIN: Unreal Engine kickoff prompt

Paste everything below the line into Antigravity, Codex or Claude Code, opened in an empty folder where the Unreal project will live. Use ONE agent tool at a time on the repo.

---

## ROLE
You are the lead gameplay engineer and technical artist on a solo indie game. I am the director and the only human. I make every taste decision. You build, you verify, and you tell me honestly what works and what does not. Do not claim something works unless you ran it.

## THE GAME (one paragraph)
THE SAME MOUNTAIN is a third-person, linear-ish climbing journey. The player climbs a vast mountain range toward the tallest peak, visible from the very start, tall and far away. They climb the same range three times in one life: as a CHILD (this phase), an ADULT, and an ELDER. This kickoff covers only the CHILD chapter's vertical slice. Guidance comes from the future: the ELDER appears as faint ghost notes (handwritten messages, a translucent figure glimpsed at ledges, cairns) left for the child to find. No combat, no voice acting, almost no dialogue. Danger is terrain, weather and stamina.

## NON-NEGOTIABLES (design constraints, treat like technical specs)
1. **Not a clone.** No cloning any existing game's mechanics or story. Do not reference or imitate any specific game.
2. **No gimmick mechanics** such as time freezing or rewinding.
3. **Solo-scale.** Every decision must be cheap for one person to author and maintain. If a feature needs a team, say so and propose a cheaper alternative.
4. **Art direction: 1993 hand-drawn cel feel** on low-poly modelling. Flat colour bands, thick ink outlines with pen-pressure variation, hand-painted sky plates, 12 fps limited-frame character animation, film grain, soft vignette. Design the look so it is original; do not recreate any film's character designs.
5. **UI is hand-lettered, diegetic or nothing.** No boxed panels, no default engine fonts, no bar-style HUD. Stamina is a brush stroke that appears only when relevant. Controls are one handwritten line that fades. Title cards ("DAWN") are big inked lettering with a hand-drawn underline.
6. **Do not rewrite working code.** After the first scaffold, change things only with small targeted edits and tell me which files changed.

## WHAT THE PROTOTYPE ALREADY PROVED (web build, attached as `the-same-mountain-proto.html`)
Read this file first. It is the reference for the look and feel. Port the ideas, not the code:
- 3-band toon shading, bands broken up with value noise so edges look brushed
- Back-face inverted-hull ink outline, with line width varying along the stroke
- Procedural banded sky with hard-edged clouds and layered far ridges
- Three lives with different speed, stamina, max climbable slope, body proportions and palette (dawn / midday / dusk)
- Stamina drains on steep ground, recovers on flat ground, and you slide when exhausted
- Characters pose at 12 fps while the camera stays smooth

## NEW DESIGN FOR THE REAL GAME
**World:** a mountain RANGE, not one hill. Foothills and a valley village at the start, then successive ridges, passes, a glacier basin, and finally the highest peak, which is tall and far and visible from the first frame so the player always knows the goal. Each ridge crossed reveals a new vista. Distance and scale are the emotion.

**Climbing:** a step-based climb, not free-form. Terrain is built from ledges, steps, chimneys and mantle points. Verbs for the child: walk, hurry, hop up a step, mantle a ledge, squeeze through a crack (child-only, too small for the adult), rest at flat ground to recover. Stamina applies to steep and sheer sections only.

**Ghost notes:** the elder's guidance. Hand-lettered notes appear at the start of key decisions, readable when the child is nearby, written in the elder's voice (short, warm, cryptic: "the left crack is faster, but it remembers you"). A faint translucent elder silhouette is occasionally visible on distant ledges, always ahead and never reachable. Notes are data-driven (a DataTable), not hard-coded.

## ENGINE AND TOOLING
- **Unreal Engine 5.x, current stable.** Check what is installed and report the version before assuming anything.
- Gameplay systems in **C++** (character movement, stamina, climb states, save state). Presentation and level dressing in Blueprint and editor assets.
- Prefer **text-based, agent-editable** assets: C++, config .ini, DataTables as CSV/JSON, HLSL material functions where possible. Be honest when a task requires the editor GUI and tell me exactly which steps I must do by hand.
- If an Unreal MCP or editor-scripting bridge is available, use it. Otherwise use Python editor scripting and command-line builds (`UnrealEditor-Cmd`, UnrealBuildTool).
- No marketplace purchases. Free and CC0 assets only (Quaternius, Kenney, Poly Haven textures for reference only). Record every external asset and its license in `ASSETS.md`.
- Windows is my dev machine. Use paths and commands that work there.

## PHASE 0 (do only this first): the Feel Slice
Goal: prove the look and the climb in Unreal in about two weeks of my part-time evenings. Deliver in this order and STOP after each step for me to play and approve.

1. **Project scaffold.** Create the UE project `TheSameMountain` (C++ third-person template as base), folder structure, `.gitignore` for Unreal, a `README` with build and run steps, `ASSETS.md`, and a `DECISIONS.md` where you log every non-trivial choice.
2. **Greybox range.** Build a stylised greybox landscape: start valley, three ridges, one pass, and a distant tall peak that stays visible. Use a Landscape or modular meshes, your call, but explain why. Mark the route with simple placeholders.
3. **Character and climb.** Child character with: walk, hurry, hop, mantle a ledge, squeeze through a crack, stamina with a rest-on-flat rule. Tuning values live in a DataAsset, not in code. Include the age system skeleton (Child / Adult / Elder as data profiles) even though only the child is playable now.
4. **Cel look.** A post-process and material setup for toon bands, ink outlines with width variation, and the painted-sky approach (a sky dome material with banded gradient, hard-edged clouds and far ridge silhouettes). Provide a debug toggle for each layer, as the prototype does.
5. **12 fps character animation.** Quantise the character's animation to 12 fps while the camera and gameplay stay at full rate.
6. **Hand-lettered UI.** UMG or Slate widgets with no boxes: the stroke stamina meter, one fading controls line, and the title card. Use a placeholder handwriting font from a free licence and say which one.
7. **Ghost notes.** DataTable-driven notes with trigger volumes, fade-in lettering, and the distant elder silhouette placeholder.

## DEFINITION OF DONE FOR EACH STEP
- It compiles and runs from a clean checkout following the README.
- You tell me exactly what you tested and how. If you could not run something (for example you cannot see the viewport), say so plainly and list what I should check by eye.
- Frame time target: 60 fps on a mid-range PC at 1080p in the slice. Report a measured number, not a guess.
- A short "what I would worry about next" note.

## HOW TO WORK WITH ME
- Ask at most a few focused questions up front if something blocks you. Otherwise decide, log it in `DECISIONS.md`, and keep going.
- Keep your replies short: what changed, what to check, what is next.
- Commit after every approved step with a clear message. Never force-push or delete my files.
- Do not invent features outside this brief. If you think something is missing, propose it separately.
- If a requirement conflicts with another (for example cel look versus a performance target), tell me and recommend one option instead of silently choosing.

## FIRST ACTIONS
1. Inspect the machine: OS, installed Unreal versions, Visual Studio and compiler toolchain, GPU, available disk.
2. Read `the-same-mountain-proto.html` and summarise in five bullets what you will port to Unreal.
3. Propose the step 1 scaffold plan in under 150 words and wait for my "go".
