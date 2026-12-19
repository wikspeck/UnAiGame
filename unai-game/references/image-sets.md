# Plan and produce game image sets

## Start with a shot and surface inventory

Walk the planned route on paper from the menu through first interaction and later close-ups. Include reverse angles, dialogue, inspection, cinematics and state changes. Identify what the player must recognize, read or distinguish. Inspect existing assets first. Mark reuse of an identical product separately from a new variant.

For each set record a stable ID, shot or interaction, target mesh and UV region, required views or variants, exact copy, aspect ratio, approximate on-screen size at closest use, transparency or masks, source and destination, priority and status. Group related items into batches. Start with the items that define the scene or carry gameplay information. Update the inventory when a camera move reveals a new surface.

Choose an era, palette, print process, lettering, texture density and wear language. Establish one representative image and test it on a simple mesh at gameplay distance before producing the family. Revise the plan if the item is illegible or the UV layout wastes detail.

## Example inventory for a PS1 roadside horror game

These are illustrative production choices. Adapt quantities and language to the actual scene.

| Set | Produce | Placement and test |
| --- | --- | --- |
| Fuel grades | Three sibling labels for Super E5, Super E10 and Diesel with distinct lettering, shapes and color bands | Match each nozzle, selector and price row. Check recognition in dim light without relying on color alone |
| Shelf products | Three fictional soda flavor wraps and two different snack packets, with fronts, side copy and backs where inspectable | Lay wraps flat, hide joins at the rear and reuse the exact label for copies of one flavor |
| Advertising | A faded coffee window poster, a landscape car-wash banner and a narrow counter offer | Compose each for its own dimensions. Carry the shop identity across them and keep the window sightline clear |
| Station identity | Fascia lettering, pump numbers, opening hours and a backlit price board mask | Keep changing prices separate from printed artwork. Check emission at night |
| People | Separate clerk and traveler head sets, uniform and jacket textures, trousers, footwear and any visible badges | Check each character in dialogue, profile, walking away and under the canopy light |

For a story clue, plan its readable close-up and any altered state explicitly. Keep recurring details consistent across scenes.

## Produce usable files

Use available image creation tools and original or authorized sources. Generate actual artwork when requested or needed for implementation. A prompt list or mood board alone leaves production unfinished. For unavailable tools, identify missing files and clearly mark temporary substitutes.

- Create flat, front-facing artwork at the target proportions. Exclude mockup scenery, camera perspective, cast shadows and reflections from base color. Use transparent cutouts for isolated decals where appropriate. Keep precise copy and numbers editable and typeset them separately if generation distorts them.
- Use a contact sheet to review consistency. Deliver individually addressable images or a UV-mapped atlas with documented regions and edge padding. Never place the whole reference sheet on a single prop. Keep editable masters separate from runtime exports.
- Use descriptive names such as station/pumps/e10_label and characters/clerk/head_basecolor. Track source, material assignment and import status. Check spelling, missing files, duplicate variants and UV orientation after import.

## PS1 characters: wrap the artwork onto the model

1. Establish one consistent fictional identity per person. Prepare matching front, left profile, right profile, back and crown references with neutral lighting, aligned eyes, ears, jaw and hairline. Keep a consistent expression across angles. Use the same identity reference throughout. Check for accidental face drift between views.
2. Shape a continuous low-poly head with enough depth for forehead, cheeks, jaw and skull. Let the texture carry the eyes, brows, nose, lips, hair and subtle shading. Avoid separate primitive eyes, modeled facial details and a floating face plane. Keep proportions and silhouette recognizable from the side.
3. Unwrap the head in Blender. Allocate the most UV space to the face. Project the front onto the front region, blend the profiles at the temples and finish the back and crown. Place seams behind ears or in hair. Inspect for duplicate eyes, stretched mouths and mismatched skin tones. Keep one usable head atlas per identity or clearly separated atlas regions.
4. Model the clothed silhouette with appropriate jacket volume, cuffs and hems. Prepare matched garment front, back, sleeves and side panels. Map collar, pockets, folds, stitching, fasteners, fabric and badges directly onto those UV islands. Align seams at shoulders and waist. Keep asymmetric lettering unmirrored. Add geometry where it changes the silhouette.
5. Keep a clear master. Downsample a runtime copy and tune filtering at the actual camera distance. Favor recognizable faces and readable clothing details over heavy pixelation. Check for shimmer and atlas bleed in motion.
6. Review a full turn, overhead view, close dialogue and moving poses in engine. Inspect elbows, shoulders and neck for texture distortion. Compare each person against their identity reference. Fix visible seams and recheck. Distinguish files created, surfaces mapped and views actually verified in the final report.
