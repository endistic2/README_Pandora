# VFX

How we build battle effects, learned from Steve's reference videos ([VFX breakdowns](vfx-breakdowns.md)) and from the 32 open source files Steve shared ([VFX files](vfx-files.md)), which hold 4,495 emitters.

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

## The bright and dark pair

This is the trick the files share most. Put the same texture in two emitters:

1. **Bright copy:** Brightness 3 to 15 (up to 50 to 100 on small sparks).
2. **Dark copy:** same color with Brightness 0.1 to 0.3, or black. ZOffset 0.01 to 1 lower, and often a slightly longer life.

The bright copy burns off first and leaves a dark edge. We tested it by rebuilding the Yay crescent in Studio: without its dark copies the crescent looks like pale glass, and with them it looks solid and glows. One color runs through every layer, and mostly Brightness changes. Steve's rule: dark copies are optional, since vibrant colors with strong contrast can do the job. When one helps, prefer a darker copy, with negative LightEmission on just a few layers.

## Properties

"Typical" is the middle half of all 4,495 emitters.

- **Lifetime:** typical 0.3 to 0.9 s. Flashes 0.03 to 0.11, slashes 0.1 to 0.4, smoke 0.7 to 3, ground cracks up to 6.
- **Rate and Emit:** 86% are switched off and fired by a script, using the attributes `EmitCount` (47% use 1, 20% use 2), `EmitDelay` and `EmitDuration`. Bursts of specks use 10 to 70. Looping auras use a high Rate and a short life.
- **Brightness:** typical 1 to 15. Small sparks and flashes go to 40 and above.
- **LightEmission:** 0 on 54%, for shapes and smoke, so dark layers stay dark. 1 on 25%, for flares and glows. Below 0 on 8%, to keep fire and slashes solid and saturated.
- **LightInfluence:** 0 on 90%, so the effect looks the same day and night. Smoke, dust and rocks use 0.2 to 1 so they fit the scene. Brightness only works fully at 0.
- **Size:** 54% grow, fast at first: about 55% of full size at 0.2 of the life, 80% at 0.4, 97% at 0.7. Flashes and specks shrink to 0. Size keys that jump to 0 and back make a twinkle.
- **Transparency:** 46% fade out, 37% stay solid and let the flipbook or size end them. Loops fade in and out (1, 0, 1). Wind rings start at 0.7 to 0.95.
- **Squash:** above 0 is tall and thin, below 0 short and wide. 72% leave it at 0. Streaks grow from 0 to 1 to 3 over their life, and stars pop open the other way.
- **Speed and Drag:** still layers use Speed about 0.001, because velocity orientations need a direction. Streaks use a wide speed range with Drag 5 to 15, so they shoot out and then hang. Drag is the time constant that halves speed, and below 0 it speeds up. SpreadAngle `0, 180` with a sideways EmissionDirection makes a flat ring of smoke or sparks.
- **Orientation:** `FacingCamera` (42%) for flares, smoke and specks. `VelocityPerpendicular` (31%) for flat rings, circles and slashes. `VelocityParallel` (25%) for streaks, spikes and pillars, usually with Rotation 90 or -90.
- **Flipbook:** 47% use one, mostly 4x4 or 8x8 in `OneShot`. OneShot ignores `FlipbookFramerate` and plays once over the lifetime, so Lifetime sets its speed. `Loop` tops out at 30 fps.
- **RotSpeed:** 20 to 1,000 on wind and rings. Slashes stack copies turning opposite ways.
- **ZOffset:** steps of 0.01 between flat layers, -0.01 to -2 for dark copies, 3 to 10 for impact flashes. Put layers that will move on attachments named after their offset, such as `ZOffset_0.1`, so the stack is easy to read. `LockedToPart` is on for 27%, for circles and auras that must stay on the character.
- **PointLight:** neither Brightness nor LightEmission lights the ground, so add one. Flash it, then tween Brightness to 0 while Range grows, over 0.3 to 0.9 s.

## Beta: warp, detail and erosion

From [Roblox's announcement](https://devforum.roblox.com/t/studio-beta-particleemitter-secondary-detail-texture-warp-and-alpha-erosion-effects/5016333) (4 December 2026). Turn it on in Studio under File > Beta Features > "ParticleEmitter Detail & Warp Effects", then restart.

**Published games don't show these effects yet.** Players see the plain particle, so every effect must also look good without them.

- **Warp** bends the texture so it ripples like flame or water. `WarpContent` is a noise or normal map, `BaseWarpStrength` sets how far, and `WarpScrollSpeedX/Y` makes it flow. Strength 1 moves the image up to 10% of its width.
- **Detail** adds a second texture inside the first one, with its own size, squash and scroll. It never makes the particle more solid.
- **`AlphaErosion`** dissolves soft areas first and keeps bright parts crisp: a cheap way to break up smoke or a slash. Cost: no extra batches, but twice the vertex data. Warp costs more than detail, so keep warp textures small.

**Yay crescent settings:** all its layers warp with scroll X 1 to 2 and rotation -90, along the crescent. The bright copy uses strength 1.5 and warp size 0.2. The dark copies use 3 and 0.5, so they ripple more. Detail scrolls at Y -0.6 with size 1 to 2 and squash 1. It doesn't use erosion.

## Timing from the scripts

| Moment | Real values |
| --- | --- |
| Charge | 0.25 to 1.1 s. Trails curve inward and a circle pops open fast |
| Travel | 0.3 to 0.95 s along a bezier curve, slow start and fast end |
| Impact frame | 0.06 s high contrast, then 0.06 s inverted |
| Impact emit | 0.01 to 0.1 s *before* the projectile arrives |
| Camera | FOV 60 to 67 or blur 6 to 10 for 0.1 s, back to normal over 0.5 s |
| Slow motion | Every emitter's `TimeScale` to 0.1 in 0.25 s, then back to 1 |
| Combo, repeats | Slashes 0.33 to 0.66 s apart, hits mid swing. Copies of one burst 0.06 to 0.15 s apart |
| Cleanup | Looping emitters off at impact, destroy after 1.5 to 5 s |

**Mesh effects:** each has an invisible Start and End copy, and a script or plugin tweens between them in 0.15 to 0.6 s. A decal `Color3` far above 255, such as 2,555, makes the mesh glow.

## Real settings: Astral Sword

Read from the final file. Every layer uses the color `92, 127, 255`.

| Layer | Texture | Settings |
| --- | --- | --- |
| Blade streaks, glow | Star102, Spec25 | Brightness 6 and a 0.3 dark copy, `VelocityParallel`, squash -1, life 0.1 to 0.5, rate 60 |
| Blade energy | 4 beams from hilt to tip | Brightness 0.2 to 2, texture length 16 to 49, texture speed 0.2 to 0.4 |
| Circle, lines | Circle53, Circle18, Simple Jagged Circle | Brightness 6 and a 0.1 dark copy, `VelocityPerpendicular`. Prism Circle below at Brightness 0.2, size 12 |
| Impact, flash | Spec19 | LightEmission 1, Brightness 5, size 60, life 0.05, ZOffset 5, then a softer one that fades over 3.5 s |
| Impact, shapes | Impact37 (3 versions), Impact432, Star102 | Bright and dark versions. Star102 shoots upward, squash -1 |
| Impact, smoke | Smoke flipbook | 70 particles in a flat ring, speed 50 to 65, Drag 5 |

**Its script, in order:** show the circle and tween its light to brightness 5 (0.25 s), spin the sword 180 degrees (0.3 s, Circular), wait 0.35 s, drop it (0.4 s, Back In). The impact starts 0.3 s into the drop, just before it ends. Then the camera shakes, the screen flashes pale blue (0.2 s), the light fades while its range grows to 50 (0.85 s), looping emitters stop and the impact emits. Cleanup is at 5 s.

## For our game

- The camera is fixed, so aim flat layers at it, and use screen flashes only on big attacks. Never add screen shake: Steve does that. Keep the character's animation visible through every effect.
- Keep a clear gap between turns: the linger must end, or be faint, before the next move.
- Fast white and black flips can trigger photosensitive seizures. Limit them and offer a setting to turn them off.
- **Shape and value check:** compare against the reference in grayscale at several moments. Look for a clear silhouette with uneven, tapered spikes, three separate values (dark mass, mid color, bright core), and calm beats between bursts. Empty flipbook frames thin the dark mass.
- Play effects with ZonitoVFX and its VFX Suite. It fails to load unless `workspace.Ignore` and `workspace.Map` exist. Test heavy effects on a phone.

## Performance rules

From [Zonito's VFX optimization guide](https://docs.google.com/document/d/1CjTG9GzQnLekDYAgC-IX9ZKb9u48um5fVjbeQx76wRI/edit). Follow these in every effect.

- **Reuse textures:** share the same crescents, smoke and stars across effects. Many unique IDs mean long loads, flicker and slow phones.
- **Combine small specks:** put about 10 into one sheet, such as 5x2, with flipbook mode `Loop`, FPS 0 and a random start frame.
- **Small textures for small specks:** 420x420 at most, never 1024x1024. Search `res:420` in ZonitoVisuals.
- **Particle count:** rate is usually fine, because Roblox lowers it on weak devices. Take care near the camera, when an effect is spammed, when a script calls `Emit` (which skips that lowering), or at 1,000 or more particles in one effect.
- **Mesh flipbooks:** keep them for cutscenes, with few frames, and reuse one where possible. All their textures stay loaded, so unload the fade-in and fade-out frames once played, and the rest when the scene ends.
- **Play effects on clients:** the server tells nearby players' games to play them, and holds no VFX itself. After cloning an emitter, wait at least `task.wait(.03)` before `Emit`.
- **Beam segments:** a straight beam needs its number of transparency keyframes plus 1, or 2 if fully opaque. For a curved beam, add segments until it looks right.
