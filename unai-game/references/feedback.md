# Input, feedback and motion

Trace open, navigate, act, cancel and return. For each transition identify who owns input, initial focus, visible feedback, simulation behavior and destination. Use the project's action bindings to display current prompts. Handle device changes without resetting selection. Ignore incidental stick drift when switching prompts.

- Give controller and keyboard users a predictable focus path across groups, tabs and scrolling lists. Keep focus visible and distinct from hover, equipped and selected. Restore focus to the opener or a nearby valid item if removed.
- Let the top modal consume Back. Prevent the same press from activating the underlying view or firing a weapon on resume. Check pointer capture and cursor visibility after closing.
- On touch, account for thumb occlusion and competing camera gestures. Provide alternatives to hover. Test release outside a target and interrupted drags.
- Specify whether the world continues during overlays. In shared sessions account for events that invalidate the current choice. Keep pause UI responsive when simulation time stops.

## Choreograph one action

Separate immediate acknowledgment from confirmed outcome. For an equipment swap, respond to the press, validate ownership, update both slots and stats together on success, then settle the highlight. On failure retain the original state and explain why. Prevent duplicate commits during rapid input.

Choose motion that shows origin, relationship or consequence. A map pin expanding into a dossier should collapse back to the same location. Make recurring interactions quick and interruptible. Final state must remain clear if skipped. Test reversals midway and repeat presses during transitions.

Tune sound, haptics, pose, camera and UI as one response. Assign each cue a job. Avoid stacking shake, flash and zoom on every event. Provide reduced-motion or static equivalents and keep essential information available with audio off. Compare recordings at normal speed and frame by frame when timing is suspect.
