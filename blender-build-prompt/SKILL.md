---
name: "blender-build-prompt"
description: "Turn reference images of an object, character or scene into a structured Blender modeling prompt for Claude Code. Use when the user sends a reference and wants it modeled, built or prompted in 3D."
---

# Blender build prompt

Turn reference images into one prompt that Claude Code can follow in Blender from an empty scene to a finished model. The output is the prompt and its reference files, not the model.

The reader is a coding agent that builds with scripts and checks itself with renders. It does well with numbers, named parts and pass/fail checks. It does badly with mood words, contradictions and anything left unsaid. Write for that reader.

## 1. Study the reference first

Before asking anything, work out:

- **Type:** object, character or scene. A mixed image (a character on a vehicle) needs a main subject; ask which if it is unclear.
- **Views:** which angles are shown, whether they show the same design, and which sides are hidden.
- **Proportions:** measure the subject's bounding box in pixels in each view, with a script if a shell is available. Record length:height and width:height, plus where the main sections start and end as a percentage of the length or height. Prefer side and front views; perspective makes 3/4 views unreliable.
- **Shape:** the silhouette in one sentence, then 4 to 8 main parts from large to small.
- **Surface:** materials, finish, wear, glow, and the lighting that makes them read.
- **Disagreements between views:** AI-made references often change part counts or shapes from one angle to another. List these for the user to settle.

## 2. Ask the user

Use the question card if there is one, otherwise plain text. Ask in the user's language. Use at most two rounds, and put your best estimate in each question so it is quick to answer.

**Round 1, every time:**

1. **Purpose:** Animation, Game asset or Still render. This sets the quality profile.
2. **Real-world dimensions.** Offer an estimate from the image, but let the user give the number.
   - Object: length, width, height.
   - Character: standing height, including or excluding hair, hat and heels.
   - Scene: footprint and ceiling or tallest height, plus one object of known size.
3. **Views**, when any side is hidden: can they provide more views, or should you create a turnaround? For a still from one fixed camera, mention that hidden sides will not show, so extra views matter less.

If the user's message already answers one of these, repeat the answer back in a line instead of asking again. Never fill in purpose or dimensions silently, because every later number depends on them.

**Round 2, by purpose:**

- **Game:** target engine and platform (it varies, so ask each time); hero, standard or background asset; which parts move.
- **Animation:** which motions it must perform; whether the face needs expressions or speech; shot distance; final resolution and frame rate.
- **Still:** camera angle and crop; output size; match the reference background or use a new one.

Add a question about a view disagreement or an unclear part only if a wrong guess would mean rebuilding it.

### Check the dimensions against the image

Compare the ratios the user gave with the ratios you measured. If they differ by more than about 10%, say so before writing, with numbers: "At 1.1 m high, the front view implies about 1.5 m wide, and you asked for 1.0 m." Ask whether to keep their size, match the reference or change the design. Write the decision into the prompt so Claude Code does not have to resolve the conflict itself.

Also check that the parts fit: people inside cabins, repeated parts side by side, section lengths adding up to the total.

### Creating a turnaround

When the user wants one:

- If an image generation tool is connected, use it with the reference as input. State the cost first if the tool reports one, and get a yes.
- Otherwise, give the user a ready image prompt to run elsewhere.
- Ask for front, side, back and 3/4 back views of the same design, near-orthographic, at the same scale, on a plain background with even light. Characters stand in an A-pose with a neutral face and hands visible.
- Check the result against the original for part counts, proportions and details. Show it and get approval before writing the prompt.
- In the prompt, name the original as the main reference and the turnaround as support for hidden sides only.

## 3. Set the quality profile

These are starting points. Adjust them to the subject and show the chosen numbers to the user. Count triangles on the evaluated mesh, because modifiers change the total.

### Game asset

| Target | Hero | Standard | Background | Textures |
|---|---|---|---|---|
| Web / Three.js | 20k-60k tris | 5k-20k | under 5k | 1K-2K |
| Mobile | 10k-30k | 3k-10k | under 3k | 1K-2K |
| Unity or Unreal, PC/console | 60k-150k | 15k-60k | under 15k | 2K-4K |

- For a scene, set a total budget and split it among hero, mid and background items. Use modular pieces and instances.
- Build a high-poly version and bake it onto the low-poly one. Spend triangles on the silhouette and put small detail in the normal map.
- UVs without overlaps, except deliberate mirroring; even texel density; few material slots.
- Bake base color, normal, roughness, metallic, AO and emission as needed. Procedural nodes do not export.
- Web: GLB, OpenGL normals, compressed mesh and textures. Unity: FBX or GLB, OpenGL normals. Unreal: FBX or GLB, DirectX normals for separately imported textures; Nanite may suit rigid meshes.
- LODs and simple collision when the engine needs them. Moving parts are separate objects with the origin at the pivot.
- Final check: import the exported file into an empty scene and compare size, materials and hierarchy.

### Animation

- Clean quad topology with edge loops at every joint and around the eyes and mouth. Subdivision at render time. No fixed game budget, but the viewport must stay responsive.
- Rig matched to the motions the user named: IK/FK limbs, clear controls, named bones, no scale or roll errors. Shape keys or face bones when expressions or speech are needed.
- Mechanical subjects: separate rigid parts, correct pivots, constraints and motion limits.
- **Rig test before materials:** render a set of extreme poses. For characters: arms overhead, deep squat, twist, elbow and knee at full bend, fist, and main expressions. Fix collapsing volume, stretching and clothing clipping. A rig fault found after texturing costs far more to fix.
- Render settings chosen for time per frame, with one short test clip to check flicker and deformation.

### Still render

- Detail goes where the camera sees it. Hidden sides only need enough shape for correct shadows and reflections.
- No fixed polygon limit; keep it within available memory. Real geometry, displacement, hair systems and procedural materials are all allowed. No baking or export.
- Match the camera first: focal length, height, angle and crop. Then match the light.
- Cycles, AgX, denoising, at least 256 samples for the final. Bevels on all hard edges so they catch light.

## 4. Write the prompt

Write the prompt in English, as a file named `[subject]-blender-prompt.md`. Use this order. Leave out lines that do not apply, and replace every bracket with a real value.

```
Build a [quality level] [subject] in Blender for [purpose], matching the reference images.

REFERENCES
- refs/[file]: [view]. Main reference.
- refs/[file]: [view]. Use for hidden sides only.
- Open and study every file before modeling. Where they disagree: [decision].

RULES
- Start from an empty scene. Derive every shape from the references.
- No AI mesh generators and no downloaded models. Model everything in Blender. HDRIs and texture sources are allowed.
- Work in one session, in small numbered scripts, one part or group per script. Never build the whole subject in one script.
- Save a new .blend after every stage, and keep PROGRESS.md with decisions, measurements and open problems, so work can resume.
- No plain primitives left as finished parts.
- [Budget and purpose limits]

SCALE AND PROPORTIONS
- Exact size: [L x W x H]. 1 unit = 1 m, Z up, front facing -Y. Check the bounding box at every stage.
- [Section breakdown with start and end measurements]
- [Silhouette in one sentence]
- [Scale check object, excluded from counts, renders and export]
- [Real thickness, gap and bevel sizes]
- If the references and dimensions conflict: [decision from the user].

FORM DETAILS
[One paragraph per main part: position, shape, count, size, how it joins its neighbors, what must not appear]

MODELING
[Method for each kind of surface, topology, modifiers, what is geometry and what is texture, separate moving parts]

MATERIALS
[Each material: base color, metallic, roughness, special properties, wear and the scale of the wear]

RIG AND MOTION
[Animation, or game assets with moving parts]

LIGHTING AND RENDER
[Engine, resolution, samples, background, lights and what each does, lens, cameras matching each reference]

STAGES
[Numbered stages, each with its check]

EXPORT
[Game only]

DONE WHEN
[Pass/fail list]
```

### Detail by subject type

- **Object:** section breakdown along the longest axis, how parts attach, what each mechanism does, thickness and gaps. If people use it, include a human dummy and clearances.
- **Character:** height in heads, body landmarks as a percentage of height, face proportions, hands, hair method, each clothing layer with thickness and how it hangs, accessories as separate objects. Neutral A-pose unless it is a still.
- **Scene:** floor plan with measurements, camera position, hero, mid and background lists with sizes, repeated items as instances, light sources and time of day. Build the room and the largest shapes before any props.

### Stages

Number the stages, because approval instructions refer to them. Adapt this list:

0. Check that Blender runs, note its version, open every reference, list main shapes and proportions, and report anything unclear.
1. Blockout at exact size, with cameras matched to the references.
2. Main forms.
3. Secondary parts and details.
4. Rig and pose test, for animation or moving parts.
5. Materials and lighting. Game assets: UVs and baking.
6. Refinement, final renders and delivery.

Include these instructions in the prompt:

- **Stop after every stage**, show the renders and wait for approval. Earlier stages are the cheapest place to fix proportions.
- At each stop, report the bounding box, the evaluated vertex and triangle counts, and what still differs from the reference.
- At each stage, render from the matched cameras and place each render beside its reference in one image. For the blockout, also overlay the silhouettes.
- List the five biggest differences per view, fix them, and compare again. Do up to three rounds per stage, and stop sooner when the remaining differences are minor. Report what is left instead of continuing to polish. An open-ended loop costs hours for little gain.
- Use low-sample previews until the final renders.

### Check the prompt before sending

- Every part visible in the reference is described, with counts.
- Section lengths add up, and parts fit inside the overall size.
- No two rules contradict each other, and nothing asks for a budget the described detail cannot fit.
- Assumptions about hidden sides are marked as assumptions.
- Vague words such as "realistic", "detailed" or "cool" are backed by a number, a named shape or a check.
- Every file named under REFERENCES exists, with that exact name.

## 5. Deliver

- Claude Code cannot see images from this chat, so the references must travel with the prompt. If a shell is available, crop a multi-view sheet into one file per view, name them `front.png`, `side.png` and so on, and send them with the prompt file. Do not upscale or retouch them. Otherwise, tell the user which files to save and under what names.
- Tell the user to put the prompt in a new project folder with the images in `refs/`, open Claude Code there and ask it to follow the prompt file.
- In the reply, give only the chosen profile and budget, the assumptions you made, and any conflict the user should know about. Do not repeat the prompt.

When the user returns with renders, compare them with the reference and write a short correction prompt: the largest differences first, each with the part, what is wrong, and the target shape or number. Do not rewrite the whole prompt. If the same problem would affect future prompts, suggest a change to this skill.