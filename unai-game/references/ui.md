# Design around attention

Sketch over a representative gameplay frame at target size. Mark the aiming area, landing zone, subtitles, faces, enemy approaches and other regions that must stay clear. Identify what the player needs continuously, on an event, on request and only during review. Remove duplicate information unless it improves access or timing.

For each important signal define the source of truth, trigger, location, lifetime, priority and recovery. Decide what wins when events collide. Example: while the player aims, keep a dangerous overheat warning beside the reticle, combine repeated pickups into a quiet total and defer the mission summary until safe. Clear the warning on recovery. Avoid moving the reticle when digits change.

## Compose by task

- **Title and pause.** Establish the world with purposeful framing and sound. Make the likely action easy to reach. Handle first launch, existing saves and unavailable actions. Keep Resume distinct from Restart.
- **HUD.** Group signals read together. Place urgent cues close to the action without covering it. Reserve edges for stable context. Check world markers behind walls, offscreen and in clusters. Respect hidden information.
- **Inventory and loadout.** Keep selection, equipped state and proposed change visually distinct. Compare relevant deltas in place. Show capacity and consequences before committing. Preserve scroll position and a valid selection after removal.
- **Strategy and simulation.** Keep the world readable through overlays. Tie resource changes to their causes. Reveal forecasts before commitments. Use aligned figures for comparison and disclose detail on demand with controller parity.
- **Dialogue and maps.** Keep speaker identity and choices legible over moving scenes. Separate advancing text from selecting a response. Preserve map orientation, selection and zoom when returning from detail.
- **Results.** Explain the decisive action, consequence and next choice. Make a frequent retry short.

## Give lettering a recognizable voice

Choose type from the world, period and purpose. Compare actual words in two treatments when the direction is open. Shape the title through distinctive letterforms, spacing, line breaks and alignment. For a roadside station, try a custom condensed wordmark with cuts derived from the canopy trim, fixed-width price numerals and a quieter service label. Carry a related detail into menu focus or headings. Avoid default engine text with an outline on every surface.

For world text, design the sign as an object. Fit margins to its frame, align lettering with the substrate and account for viewing angle, fabrication, scale and illumination. Inspect at approach distance and close up. For UI, test the real language, accents, punctuation, numerals and fallback glyphs. Keep body text and prompts readable. If removing glow and distress leaves an anonymous heading, improve the typography itself.

## Build a coherent screen family

Use shared text styles, spacing, edge treatments and state cues. Let hierarchy change with urgency. Reserve expressive lettering for short phrases. Use readable glyphs for quantities, bindings and descriptions. Test ambiguous digits and actual localized strings. Use shape, text or position alongside color. Provide a backing or outline where scenery breaks contrast.

Design for supported aspect ratios, safe areas, text scaling and actual viewing distance. On narrow screens reflow comparisons or switch to a detail view. On wide screens keep critical cues within comfortable gaze distance. Check empty, full, locked, unaffordable, loading and error states where relevant. Include a way out and a useful reason for blocked actions. Test the densest real combination before polishing the default screen.
