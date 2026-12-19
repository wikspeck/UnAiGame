---
name: unai-game
description: Design, implement and critique video game UI and UX, including HUDs, menus, inventories, controller navigation, motion and gameplay feedback. Use also for game concepts, core loops, progression, level design, Blender environment art, game image sets, PS1 character textures, greyboxing, playable prototypes, vertical slices and game project architecture across engines, including browser games. Use web design guidance for marketing sites.
---

# UnAI Game

Start with the moment the player must make a decision. Identify what they see, what they can do, what changes and how they know it worked. Carry that through the world, camera, controls and interface.

## Set the scope

Inspect the brief, existing builds or captures, engine version, scenes, input bindings, assets and project conventions where available. Establish target devices, viewing distance, camera, pace and what the player should feel. Preserve deliberate constraints. State consequential assumptions when details are open.

Choose only the relevant guides. Keep a critique advisory, a plan actionable and a requested implementation playable where possible. Keep focused fixes local.

- For a new look, major redesign or generic result, actively research comparable games and transfer their stylistic principles using [art direction and research](references/direction.md).
- For HUDs, menus, dialogue, maps and other screens, use [game UI](references/ui.md). For interactions, navigation, transitions and game feel, use [input and motion](references/feedback.md).
- For concepts, systems, progression, milestones or prototypes, use [game planning and prototyping](references/gameplay.md).
- For spaces, missions, onboarding or encounters, use [level design](references/levels.md).
- For scene flow, code organization, data and persistence, use [project structure](references/structure.md).
- For critique and substantial implementations, use [playtesting and revision](references/review.md).

## Plan images before production

At the start of a game, level, character or asset-set task, follow [image planning and production](references/image-sets.md). Before detailed modeling or bulk generation, map the intended shots and player actions to specific images, variants and UV requirements. For implementation, create the needed image files, apply them to their intended surfaces and inspect them in context. For planning alone deliver the inventory. Keep small edits scoped to affected assets.

For PS1-style characters default to a cohesive low-poly silhouette with faces and clothing painted or photo-textured directly onto the mesh. Use the multi-view workflow in the image guide. Preserve the requested art direction and readable features.

## Study other games

For a new menu or visual direction, inspect actual game screens before choosing a style when external research is available and permitted. Use [the game comparison workflow and horror menu example](references/game-research.md). Carry observed composition, typography, lighting and timing into an original design. For small fixes follow the existing game.

## Direct the title screen and the world together

For title screens, start menus and generic-looking game UI, apply [the menu composition test](references/menu.md) before implementation and again on the rendered frame. Start with a compelling scene or graphic composition. A dark marketing panel containing a location tag, oversized headline, key legend and bright rectangular start button is a failed default. Recompose the frame before polishing widgets. Preserve explicitly requested layouts and accessibility options.

For new 3D levels, props and menu environments, use [Blender and level finishing](references/blender.md) alongside the level guide. Actively use Blender for custom geometry and editable asset production when implementing finished 3D work unless the brief or pipeline requires another approach. Keep greyboxes for testing. A playable blockout alone does not satisfy a finished environment request. Review the player's view as carefully as the menu camera.

## Check shape, surfaces, light and lettering

For finished 3D work follow the geometry, texture and lighting checks in [Blender and level finishing](references/blender.md). Build recognizable silhouettes beyond stacked blocks. Give distinct visible objects individual texture work. Reuse matching textures for identical objects. Remove unnecessary lights and investigate stray reflections. Make powered signage emit from the correct surfaces. For all visible lettering, including world signs, apply [the typography guidance](references/ui.md) and check it in the final frame.

## Build and revise

For implementation, trace one real path from input through game rules to visible outcome and back to play. Use project-native tools and editable resources. Validate the highest-risk interaction early. Extend to the requested scope once the path works. Keep test fixtures distinguishable from production content.

Inspect the result in context. For substantial work run a critique pass, correct observed weaknesses within scope and recheck the same situation. For focused changes test the affected path and its nearest failure or return path. When runtime access is limited, perform available checks and identify what remains unobserved.

Report what changed, how to reach or run it, what was actually checked and remaining limitations. Link relevant captures and cite external sources that informed concrete decisions. Separate design predictions from observed player behavior.
