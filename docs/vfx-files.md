# VFX files

What each of the 32 open source files Steve shared teaches. The shared method and typical values are in [VFX](vfx.md). The number is how many particle emitters a file has.

## Before using them in the game

Techniques are free to learn from. Steve has permission for the restricted ones but prefers that we borrow the technique. If a part is used anyway, tell Steve which one.

- **LotusSlash** has a license inside: CC BY-NC 4.0 by Marcidfounddead (@Marcid). Credit is required and commercial use isn't allowed. **HanamiLotusSwarm, ArtemisArrowRain and StarStruck** look like the same creator's work but contain no license. Ask before using.
- **firedragon** has a Splines script that forbids changing or sharing it. Write our own bezier code. **day1 and day4** (booderman529) are free to use, and credit is appreciated.

## Slashes

- **Yay crescent again (18):** flat crescent in bright and dark copies, seven beams trailing behind, stars, light. The only file that uses warp and detail.
- **Slashes (46):** ice and leaf. The crescent is four curved beams (one dark, 20 wide), turned 179 degrees in 0.15 s. The hit emits halfway.
- **fancyslash (83):** all white, so it is easy to recolor. A 25-wide curved beam with a black twin, and a slow-motion hit.
- **slash blue (225):** blue and purple gradients. About 12 slash flipbooks at once, "glitch" beams, a blast at ZOffset 35 so it covers everything.
- **SolBadguy (189):** orange-red slash, stab and slam. Slash copies turn opposite ways, and ground burns go from color to black over 1.5 to 2 s.
- **LotusSlash (521):** green against orange, spinning wind meshes, 40 beams shooting outward.
- **Ayato Showcase (84):** a five-hit combo on a timer, each hit its own copy of the effect. A star flash ends the sheathing.
- **clorinde (194):** violet. Three shots, each bigger, with dark smoke behind every flash. The gradient runs from pale violet to near black.
- **day1 LightAxes (55):** gold. Vanish, dash 20 studs in 0.175 s, reappear, spin. Lightning flickers with transparency keys that snap between 0 and 1.

## Projectiles

- **Magic Missiles (56):** one missile in four colors. Only the color changes, so one build gives four spells.
- **Missile Sequence (50):** fixed camera like our game, so the best timing model for us. Three missiles 0.11 s apart, then a big one.
- **Flame Beziers (38):** ten missiles rise, hang above the target, then curve down.
- **Mildly wet projectiles (41):** random curves. The impact fires 0.1 s early so it never feels late.
- **VFX Water (42):** a water ball lasting 0.2 s with a trail, then a splash from 14 to 32 studs. The mesh flipbook is 16 separate images, which is heavy. **WaterPractice (20)** gets a similar look from a spinning model with curved trails.
- **nnoonooooo (10):** the smallest full projectile and impact. Good to copy first.
- **ArtemisArrowRain (287):** green. Windup, arrow, rain circle. Storm meshes repeat with random rotation.
- **firedragon (202):** a dragon mesh with a dark red outline mesh. Twelve looping fire layers are pushed backward so the flames sweep behind it.

## Impacts and bursts

- **Astral Sword (59):** the full tutorial build, with settings in [VFX](vfx.md#real-settings-astral-sword).
- **Constellations (29):** three beats: star, second star at 0.5 s, burst at 0.68 s. **Astral Redesign (31)** is a single hit: flash at 0 s, the rest 0.015 s later.
- **Colouring Practice (27):** color changes over life, yellow to green to almost black, so the smoke seems to cool.
- **Phoenix Flames (45):** fire runs white, teal, orange, black. The hottest color comes first.
- **flame spell (48):** a circle opens for 0.9 s, then ten pillar flipbooks stack at 1.1 s. The best charge and release example.
- **BarrageOS (34):** purple, 0.85 s in total. Stretched fists with black twins. Smoke and rocks take the ground's color.
- **StarStruck (660):** one impact copied five times in a line, 0.15 s apart. Orange against violet.
- **HanamiLotusSwarm (1,260):** 18 lotuses with about 70 emitters each. Pretty, but too heavy for a phone.
- **day4 LightThrust (55):** the clearest impact frame: a white outline with high contrast for 0.06 s, then inverted for 0.06 s.

## Support, auras and style

- **Healing_VFX (10):** a ring, plus signs, specks and a faint aura. Our model for support effects.
- **JaxelosStar (51):** a slow star with soft glows that breathe over 2 s, and five beams that act as light shafts.
- **DARKvfx (24):** a black, spiky orb with a purple core overhead, and a small one in the hand. Black layers live 0.03 to 0.25 s, so the outline keeps changing. We rebuilt it with 17 emitters: Brightness does nothing on pure black, so its paired black copies merge into one.
- **QP2V40OS (1):** almost no particles. Black models with colored `Highlight` outlines and lightning that jumps around.
