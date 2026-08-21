---
name: iterative-image-editing
description: Preserve visual identity and asset stability across repeated image revisions. Use when editing the same image over multiple rounds, maintaining character or object consistency, revising sprites, key poses, animation assets, or game art, creating variants from approved art, recovering from visual drift or hallucinated changes, or deciding between generative editing and deterministic pixel operations.
---

# Iterative Image Editing

Treat repeated image work as a versioned asset pipeline. Assume a generative editor may resynthesize unrequested regions; never imply that prompting alone guarantees pixel-identical preservation.

## Keep These Invariants

- Keep every approved master immutable.
- Branch each candidate from the latest explicitly approved master, not from a rejected or uncertain candidate.
- Make one localized semantic change per pass; allow two only when they are tightly coupled.
- State both the requested delta and the protected lock set.
- Preserve source files and write a new version for every candidate. Never overwrite the master.
- Treat generative locks as best-effort constraints. Use deterministic operations when pixels, coordinates, colors, registration, or dimensions must remain exact.

## Classify the Edit Before Acting

Choose the least destructive method that can satisfy the request.

1. **Generative edit:** Use for pose, expression, material, design, lighting, painted detail, or semantic replacement where limited variation is acceptable.
2. **Deterministic edit:** Use for resize, crop, canvas extension, exact recolor, alpha cleanup, layer movement, pivot or anchor placement, sprite-sheet packing, registration, and exact layout.
3. **Hybrid edit:** Generate only the isolated new element or region, then composite, mask, align, and export deterministically.

If the requested precision is incompatible with generative editing, say so plainly and switch methods instead of promising exact preservation.

## Establish the Edit Contract

Derive a compact contract from the user's request. Ask only when a missing target image or unresolved choice would materially change the asset identity.

```text
Mode: Surgical edit
Master: <approved file and version>
Change only: <one measurable delta>
Editable region: <object, mask, crop, or coordinates>
Lock: <identity, silhouette, pose, camera, palette, lighting, canvas, alpha>
Forbidden: <new objects, redesign, reframing, style drift>
Output: <new version; never overwrite master>
Acceptance: <observable comparison against master>
```

Replace vague phrases such as “keep everything else the same” with a short explicit lock list. Keep the contract concise; long descriptive prompts create new opportunities for reinterpretation.

## Execute and Verify

1. Inspect the master before editing.
2. Use the approved master as the primary target image. Use a model sheet, palette, or prop sheet only as supporting references.
3. Isolate the editable region with a crop or mask when possible.
4. Split unrelated changes into separate branches.
5. Name outputs monotonically, for example `hero_master_v03.png`, `hero_sword_v04a.png`, and `hero_sword_v04b.png`.
6. Compare the candidate with the master for face, silhouette, proportions, pose, camera, palette, lighting, background, canvas, and transparency.
7. Accept the candidate only when the requested delta is present and protected attributes remain within tolerance.
8. Promote an accepted candidate to a new master only after explicit approval.

Never repair a drifted whole-image candidate through another whole-image generation. Reject it, return to the last accepted master, tighten the editable region, and retry only the unmet delta.

## Recover From Drift

When identity, anatomy, style, framing, color, or unrelated details begin changing:

1. Stop the edit chain.
2. Identify the last explicitly accepted master.
3. Discard later candidates as edit bases.
4. Restart from the master with one smaller delta and a tighter region.
5. If the same unwanted mutation occurs twice, change methods: isolate, composite, rig, or use a deterministic editor. Do not continue regenerating in hope of convergence.

For long sessions, checkpoint the approved master and compact contract, then begin the next revision from those artifacts rather than relying on conversational memory.

## Handle Animation and Game Assets

- Lock a character model sheet, palette, proportions, costume, and equipment before animation production.
- Do not generate every animation frame independently.
- Prefer slicing and rigging approved art for interpolation and repeated motion.
- For a material pose or viewing-angle change, keep two separate authorities: an immutable **Appearance Master** for identity and an approved **Motion Master** for the pose or direction. Never let a Motion Master replace the Appearance Master.
- Approve the first Motion Master or key pose before producing the rest of a cycle.
- Generate only necessary key poses directly from the same Appearance and Motion Masters. Never derive a generative pose from the preceding animation frame.
- Create a separate directional Motion Master when introducing a materially new camera direction such as side, rear, or three-quarter view.
- Use `Contact → Down → Passing → Up` as the default walk-cycle key-pose pattern, not a mandatory template. Adapt gait, frame count, camera angle, and secondary motion to the character and gameplay.
- Validate identity, silhouette, joint landmarks, prop geometry, occlusion, and ground contact before in-betweening. Reject a drifted pose and restart it from the masters instead of repairing it from another frame.
- Preserve canvas size, registration frame, anchor, pivot, transparency, naming, and export dimensions deterministically.
- Keep variant layers such as blink, mouth, weapon, and effects separate when the engine or rig supports them.
- Follow the team pipeline: Sara sets direction and gives final visual approval; Iris creates production art; Maya handles rig, slice, animation, and export; Dex integrates the exported asset.

## Report Honestly

Distinguish these outcomes:

- **Pass:** The requested delta is present and locks remain within the stated tolerance.
- **Usable with drift:** The result may be artistically useful but is not a faithful revision; do not promote it silently.
- **Requires deterministic handling:** Exact preservation cannot be guaranteed by generation.
- **Rejected:** Return to the master and do not use the candidate as the next edit base.
