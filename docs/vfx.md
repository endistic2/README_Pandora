# VFX

How we build battle effects, learned from Steve's reference videos. The videos themselves are explained in [VFX breakdowns](vfx-breakdowns.md).

Notes marked *(guess)* come from watching, not from a file. Correct them once the effect's `.rbxm` has been checked.

## Tags

- **ATTACK / ATTACK ANIMATION:** effects tied to an attack: slashes, projectiles, hits, explosions.
- **SUPPORT / SUPPORT ANIMATION:** effects tied to helping or strengthening: healing, auras, barriers.

## The five beats of an attack

1. **Charge (0.3 to 1 s):** something small and bright gathers at the caster. It tells the player where to look.
2. **Travel:** a bright head with a long tail of beams, trails and loose particles.
3. **Impact frame (1 to 3 video frames):** the whole screen flips to black and white, or to one flat color.
4. **Burst (0.1 to 0.3 s):** everything is at its brightest and biggest. Rings, spikes and sparks fire at once.
5. **Linger (0.5 to 1.5 s):** the bright layers go first. Smoke, embers, cracks and rocks stay behind and fade.

Support effects skip the impact frame. They loop softly, rise upward and keep the character visible.

## What each layer does

| Layer | Made with | Job |
| --- | --- | --- |
| Core | Large flare or impact texture | White-hot center, gone in about 0.1 s |
| Shape | Mesh, or a slash or smoke flipbook | The outline you remember |
| Dark | Black smoke, slash or spikes | Contrast, so the bright parts stand out |
| Rings | Flat ring texture, or shockwave mesh | Shows force spreading along the ground |
| Streaks | Stretched particles, beams, trails | Speed and direction |
| Specks | Small stars and sparks | Fills gaps and outlives the burst |
| Ground | Cracks, rocks, glow, `PointLight` | Ties the effect to the world |

## Controls

- **Transparency:** bright layers appear at once and fade fast. Many flipbooks also break into pieces, so the shape dissolves instead of only dimming.
- **Size:** grow quickly, then slow down. Shrinking to a point reads as gathering or as ending.
- **Squash:** above 0 makes a particle tall and thin, below 0 makes it short and wide. Change it over the particle's life for streaks and pops.
- **Color:** one main color, a white core and a dark partner. Most library textures are white or gray, so the emitter sets the color.
- **Light:** `Brightness` makes a layer glow and `LightEmission` blends it additively. Neither lights the ground, so add a `PointLight`.
- **Orientation:** `FacingCamera` for flares and smoke, `VelocityPerpendicular` for flat ground circles, `VelocityParallel` for streaks.
- **ZOffset:** decides which layer draws in front. Dark layers go slightly behind, flashes well in front.

## Real settings: Astral Sword

Read from the Properties window in Zonito's build video. He was still editing, so final values may differ. Every layer uses the color `92, 127, 255`; only brightness changes.

| Layer | Texture in our library | Settings |
| --- | --- | --- |
| Blade streaks | Spec25 | Brightness not shown, `VelocityParallel`, squash -1, life 0.1 to 0.5, rate 60 |
| Blade glow | Spec25 | Brightness 6, size 3, ZOffset 1 |
| Blade energy | Beam from hilt to tip | Brightness 3, texture length 15, texture speed 1, ZOffset 0.3 |
| Circle, dark base | 3D Orb Overlay Downward | Brightness 0.1, size 14, `VelocityPerpendicular`, ZOffset -0.1 |
| Circle, bright lines | Prism Circle | Brightness 3, size 13, `VelocityPerpendicular`, ZOffset about -0.01 |
| Rising stars | Star102 | Disc shape, speed 3 to 6, drag 0.3, life 0.8 to 1.2, rate 60 |
| Impact, dark | Impact37 | Brightness 0.1, ZOffset 3.5, life about 0.07 to 0.11, rate 0 |
| Impact, flare | Flare295New | Brightness 1, LightEmission 1, size about 50, ZOffset 5 |
| Impact, smoke | Fancy Dissapearing Smoke | Speed 35 to 65, spread 0/180, life 0.6 to 1.5, rate 0 |

The texture IDs in the video match our library for Spec25, 3D Orb Overlay Downward, Prism Circle, Star102 and Impact37. Our Flare295New has a different ID, and the smoke's ID wasn't readable.

Rate 0 means the emitter only fires when a script calls `Emit`. Brightness 0.1 turns a normal texture into a dark layer.

**Its script, in order:** show the circle and tween its light to brightness 5 (0.25 s), spin the sword 180 degrees (0.3 s, Circular), drop it (0.4 s, Back In). It waits only 0.3 s, so the impact starts before the drop finishes. Then it shakes the camera, flashes the screen pale blue, fades the light over 0.85 s, stops the looping emitters and emits the impact.

## For our game

- The camera is fixed, so aim flat layers at it, and use screen flashes and shake only on big attacks.
- Keep a clear gap between turns: the linger must end, or be faint, before the next move.
- Fast white and black flips can trigger photosensitive seizures. Limit them and offer a setting to turn them off.
- One creator's black hole video says "RIP my fps". Test heavy effects on a phone.

## Performance rules

From [Zonito's VFX optimization guide](https://docs.google.com/document/d/1CjTG9GzQnLekDYAgC-IX9ZKb9u48um5fVjbeQx76wRI/edit). Follow these in every effect.

- **Reuse textures:** share the same crescents, smoke and stars across effects. Many unique IDs mean long loads, flicker and slow phones.
- **Combine small specks:** put about 10 into one sheet, such as 5x2, with flipbook mode `Loop`, FPS 0 and a random start frame.
- **Small textures for small specks:** 420x420 at most, never 1024x1024. Search `res:420` in ZonitoVisuals.
- **Particle count:** rate is usually fine, because Roblox lowers it on weak devices. Take care near the camera, when an effect is spammed, when a script calls `Emit` (which skips that lowering), or at 1,000 or more particles in one effect.
- **Mesh flipbooks:** keep them for cutscenes, with few frames, and reuse one where possible. All their textures stay loaded, so unload the fade-in and fade-out frames once played, and the rest when the scene ends.
- **Play effects on clients:** the server tells nearby players' games to play them, and holds no VFX itself. After cloning an emitter, wait at least `task.wait(.03)` before `Emit`.
- **Beam segments:** a straight beam needs its number of transparency keyframes plus 1, or 2 if fully opaque. For a curved beam, add segments until it looks right.
