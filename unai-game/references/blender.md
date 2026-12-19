# Blender production and environment finishing

## Establish the shot and route

Inspect available Blender installations, project source files, import settings and engine scale. Respect the requested style and performance target. Collect relevant reference views for construction, materials and lighting. Plan a top-down route and key frames at player height: arrival, decision point, close interaction, reverse view and any menu shot. Give each a focal point, depth layers, light source and readable path.

Test dimensions with the real controller first. Mark traversable widths, eye height, door swing, steps, cover, slopes and camera clearance. Transfer these measurements or a scale proxy to Blender. Keep gameplay triggers and spawn points aligned with the approved layout.

## Author actual assets

- Use Blender interactively or run a reproducible bpy script in background mode. Work in a new source file or a safe copy. Save editable .blend sources in the project's art source location. Execute scripts and inspect their output. If Blender cannot run, report that and label any script or proxy as unverified.
- Build one representative section and import it early. Check a doorway, a material and a moving pivot before producing the full kit. Organize collections by reusable modules, unique landmarks and dressing. Set sensible origins, dimensions, normals and UVs. Keep source modifiers editable and export evaluated meshes where appropriate.
- Model the details players see at their closest distance. Give openings real depth, supports plausible connections, roof edges thickness and doors usable frames. Spend silhouette detail on landmarks and interactive props. Use deliberate facets, painted detail and consistent texture density for low-poly art. Avoid shipping stacked primitives as finished props.
- Reuse modules with controlled variation in spacing, orientation, age and material. Break repeated outlines in groups. Place objects for a reason, such as wheel wear near pumps, a delivery path behind a shop or patched concrete at a drain. Leave navigation and interaction zones clear.

## Finish in engine

Export using the established project format. Keep one authoritative import path to avoid duplicate assets. Verify scale, axes, pivots, UV seams, material assignments, texture filtering, collision and lighting after import. Build editable scene instances and wire gameplay in the engine.

Separate foreground, middle distance and horizon through silhouette, value and atmospheric depth. Give visible fixtures a corresponding pool of light. Check contact shadows, glass, reflection direction and readable dark values. In a night forecourt, vary asphalt roughness along wheel tracks, show interior depth behind the window and stagger tree clusters beyond the light. Check the result with post-processing disabled before relying on fog or grain.

## Walk the finished space

Capture the planned views in the running engine where possible. Walk slowly along walls, look behind landmarks and revisit the route at full speed. Inspect for floating assets, seams, obvious tiling, clipping, blocked signage, empty backs, invisible barriers and confusing light cues. Fix the most visible failures and recapture those angles. Recheck navigation and checkpoints after geometry changes.

Profile the busiest view on available hardware. Check shadow cost, material count, overdraw and repeated mesh cost before optimizing. Use appropriate instancing, visibility ranges or simplified collision where measurements justify them. Report source files, exported assets, engine integration, views inspected and any missing runtime or target-device checks separately.
