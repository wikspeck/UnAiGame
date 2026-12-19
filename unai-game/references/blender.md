# Blender production and environment finishing

## Establish the shot and route

Inspect available Blender installations, project source files, import settings and engine scale. Respect the requested style and performance target. Collect relevant reference views for construction, materials and lighting. Plan a top-down route and key frames at player height: arrival, decision point, close interaction, reverse view and any menu shot. Identify the focal point, depth layers, existing light direction and readable path for each view.

Test dimensions with the real controller first. Mark traversable widths, eye height, door swing, steps, cover, slopes and camera clearance. Transfer these measurements or a scale proxy to Blender. Keep gameplay triggers and spawn points aligned with the approved layout.

## Author actual assets

- Use Blender interactively or run a reproducible bpy script in background mode. Work in a new source file or a safe copy. Save editable .blend sources in the project's art source location. Execute scripts and inspect their output. If Blender cannot run, report that and label any script or proxy as unverified.
- Build one representative section and import it early. Check a doorway, a material and a moving pivot before producing the full kit. Organize collections by reusable modules, unique landmarks and dressing. Set sensible origins, dimensions, normals and UVs. Keep source modifiers editable and export evaluated meshes where appropriate.
- Model the details players see at their closest distance. Give openings real depth, supports plausible connections, roof edges thickness and doors usable frames. Spend silhouette detail on landmarks and interactive props. Use deliberate facets, painted detail and consistent texture density for low-poly art. Avoid shipping stacked primitives as finished props.
- Reuse modules with controlled variation in spacing, orientation, age and material. Break repeated outlines in groups. Place objects for a reason, such as wheel wear near pumps, a delivery path behind a shop or patched concrete at a drain. Leave navigation and interaction zones clear.

## Shape before detail

Inspect key props as untextured silhouettes from the front, side and a three-quarter gameplay angle. If a row of boxes could stand in for every object, rework the meshes before adding surface detail. Use reference-specific profiles, tapers, curved sections, recesses, cutouts, seams and believable joins. Preserve genuinely square construction and intentional voxel styles. Bevel only where the material and scale warrant it.

For a pump, shape the housing around a recessed meter, cut a nozzle cradle into the side and route a flexible hose with a believable hanging curve. For a canopy, show how the fascia wraps the roof and how supports meet the underside. Keep these details legible at play distance.

## Individual texture work

Default to individually authored visible surfaces for nearly every distinct asset. Reuse the same texture set for copies of the same model, such as identical pumps. For unrelated assets, give each its own UV artwork, surface finish and recognizable details. Shared atlases can contain unique regions. Common base materials can underlie distinct painted masks, wear, lettering and roughness. A tint alone rarely hides repeated scratches.

Inspect a wide shot and a close pass for the same stain, knot, chip or crack appearing across different objects. Replace repeated marks with details driven by use and exposure. On large continuous ground or walls, combine a subtle repeating base with a unique large-scale map for repairs, drainage and traffic. Keep clean areas quiet. Allocate resolution by screen coverage and avoid duplicating identical texture files.

## Finish in engine

Export using the established project format. Keep one authoritative import path to avoid duplicate assets. Verify scale, axes, pivots, UV seams, material assignments, texture filtering, collision and lighting after import. Build editable scene instances and wire gameplay in the engine.

Separate foreground, middle distance and horizon through silhouette, value and atmospheric depth. Start with existing sky, bounce and practical fixtures. Add a light only for a specific missing contribution from a plausible source. Check contact shadows, glass, reflection direction and readable dark values. In a night forecourt, vary asphalt roughness along wheel tracks, show interior depth behind the window and stagger tree clusters beyond the light. Check the result with post-processing disabled before relying on fog or grain.

## Light and reflection audit

Lock exposure for comparisons. Toggle suspect lights individually while viewing glass, metal and wet ground from several moving angles. Remove redundant fills and invisible point lights that create unexplained highlights, duplicate reflections or light through walls. Check material roughness, normals, reflection probes and screen-space artifacts before changing the lighting rig. Preserve legitimate highlights. Restore gameplay exposure and repeat the camera move.

For powered signs, separate unlit housing, face and luminous areas. Mask neon to the tubes, LEDs to active segments and a backlit box to its translucent face with opaque print blocking transmission. Tune emission in the target engine under scene exposure with bloom disabled. Preserve color and letter counters at distance. Add restrained bloom only if appropriate. Verify nearby spill against distance, occlusion and surface finish. If emission cannot illuminate surroundings in the chosen renderer, use baked spill or a tightly bounded source only when the missing light is visible. Avoid one light per letter and double-counted illumination.

Compare on and off states during testing. The sign's contribution to spill and reflections should follow its power state where dynamic. Check for stale baked glow, an unexplained bright dot on asphalt or a halo swallowing the words. Correct the responsible material or source and recapture.

## Walk the finished space

Capture the planned views in the running engine where possible. Walk slowly along walls, look behind landmarks and revisit the route at full speed. Inspect for floating assets, seams, obvious tiling, clipping, blocked signage, empty backs, invisible barriers and confusing light cues. Fix the most visible failures and recapture those angles. Recheck navigation and checkpoints after geometry changes.

Profile the busiest view on available hardware. Check shadow cost, material count, overdraw and repeated mesh cost before optimizing. Use appropriate instancing, visibility ranges or simplified collision where measurements justify them. Report source files, exported assets, engine integration, views inspected and any missing runtime or target-device checks separately.
