# Keep a playable project understandable

Trace startup to first control, a typical action, pause, failure, restart and return to menu. Identify the existing owner and lifetime of each piece of state. Fit changes to the engine and established project layout. In a small prototype keep the few moving parts together until independent lifetimes or repeated content justify separation.

| Lifetime | Example | Check |
| --- | --- | --- |
| Authored content | Item definition, encounter layout | Two instances can vary without mutating the shared definition |
| Profile | Settings, unlocks | Survives restart and handles missing older fields |
| Run | Inventory, seed, score | New run starts clean and retry follows the intended rules |
| Level | Spawned actors, doors, triggers | Reload releases listeners and restores consistent checkpoints |
| View | Focus, tooltip, temporary preview | Closing cannot silently commit a change |

Trace a feature end to end. An upgrade button submits an item ID. The game rule checks cost and eligibility, applies the change once and returns the result. The HUD and shop read the same updated balance. A rejected request leaves both unchanged. Reopening the shop reconstructs the correct view even if an event was missed.

Keep authored content editable with project-native scenes, prefabs, resources or data files. Separate stable save identifiers from display labels. Use test saves for migration checks. Keep authoring sources, imported runtime assets and generated output distinguishable. For new structure, show a compact file tree with responsibilities and where the next level or item would go.

Test re-entry and teardown. Start twice, reload during a transition, close and reopen overlays, then return to the title. Check for duplicate input handlers, stale references, persistent pause flags and repeated rewards. Avoid unrelated migrations or framework changes.
