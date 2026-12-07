Build Midgar, the city from Final Fantasy VII, as a stylized voxel scene that builds itself, as ONE self-contained file named game.html, using three.js (load it from https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js, no other libraries, no external images, models or fonts). Do not ask questions.

It will be recorded as a 30 second video in a wide strip of 1080x360 pixels, placed next to the same scene built by other AI models. Make yours the one people pick.

THE SCENE
- Non-realistic, chunky, colourful voxel style, like a toy diorama made of blocks. Not photoreal.
- It must be instantly recognizable as Midgar, not a generic island or generic sci-fi city. Midgar is a huge round city on a giant steel plate raised high above the ground on thick pillars, sitting in a grey wasteland. The plate is split like a pie into eight sectors by walls and roads that run out from the centre.
- The Shinra Building is the landmark: the tallest tower, standing in the exact centre of the plate, a dark steel skyscraper with a stepped, wider base and a flat crown with the red SHINRA lights near the top.
- Eight Mako reactors sit around the rim of the plate, one per sector: industrial towers with tall smokestacks and pipes that glow bright green with Mako energy and pump green light into the sky.
- Under the plate, in permanent shadow, are the slums: rusty shacks, scrap piles and junk stacked on the ground, lit by street lamps. The giant central support pillar holds the plate up over the Sector 7 slums.
- Typical Midgar look: steel plate edges with girders and hanging cables, highways and rail lines on top of the plate, the train running on its elevated track into the slums, Tifa's 7th Heaven bar in the Sector 7 slums, the old Sector 5 church with the patch of yellow and white flowers growing through the broken floor, the neon chaos of Wall Market, green Mako glow everywhere, smoke and steam.
- The scene has distinct, readable areas the camera will fly through: the ring of Mako reactors on the plate rim, the Sector 7 slums under the plate with the central pillar and the 7th Heaven bar, the train line, the Sector 5 church with the flowers, Wall Market, and the Shinra Building in the centre.
- At 0 s it is almost bare wasteland with the first pillars and the first slice of the plate being built, and construction already happening. Over the 30 seconds it grows into the full city: pillars first, then the plate sectors spreading out, then reactors, buildings, slums and signs. Construction must be clearly visible (scaffolding, cranes, steel beams and blocks floating or dropping into place, sparks, steam), not objects just popping in. The Shinra Building rises floor by floor through the video.
- At least 5 building types, plus scrap, pipes, rocks, roads and street detail. The train moves along its track, cars move on the plate highways, people walk in the slums and in Wall Market, reactor smoke drifts.
- Day turns into a dim green-tinted dusk, then night: during the final hero shot the plate lights up, the reactors glow brightest green, Wall Market's neon glows, and the Shinra Building's lights come on.
- The red SHINRA lights at the top of the Shinra Building are placed near the end.
- A small HUD in the top left corner: YEAR, PEOPLE, SECTORS, REACTORS. The numbers follow what happens on screen.

TIMING AND CAMERA
- 0 to 6 s: the whole city, the plate, its pillars and the wasteland are in frame, the camera orbits slowly. Building is already going on at 0 s.
- 6 to 10 s: the camera swoops low along the rim of the plate past the glowing Mako reactors and their smokestacks.
- 10 to 15 s: dive over the plate edge and fly down into the Sector 7 slums, past the giant central pillar to Tifa's 7th Heaven bar.
- 15 to 20 s: follow the train along its track through the slums to the Sector 5 church and its flower patch.
- 20 to 25 s: fly through the neon of Wall Market and climb back up above the plate.
- 25 to 30 s: rise up the side of the Shinra Building and finish on the final hero reveal of the whole finished city at night, the eight reactors glowing green around the rim, ending on the lit Shinra Building.

TECHNICAL RULES
- The page fills the window. Draw only the scene and the HUD: no titles, buttons or captions.
- Keep the top right corner (530x80 px, inset 70 px from the right edge) and the bottom left corner (490x120 px, inset 70 px from the left edge) free of the HUD, labels will be placed there.
- Expose window.setTime(t), t in seconds from 0 to 30. It sets the whole scene (construction, trains, people, camera, particles, light, HUD) for that moment. The same t must always give the same picture: simulate with a fixed time step and a seeded random generator, with no dependence on real time. It must work when called with increasing t in steps of 1/30.
- When setTime is not being called, play automatically and loop.

CHECK YOUR WORK
Run `python shot.py 0 6 10 15 20 25 29.9` in this folder. It renders game.html at those moments into shots/ and prints console errors. Look at the pictures, fix what is broken, ugly, hard to see, unrecognizable or empty, and check again. Stop when you are satisfied.

Everything not written above is your decision: art style details, colours, sky, lighting, effects, animation, extra life in the scene. Make it as detailed, colourful and polished as you can.

Your scene will look different from mine. Each run gives a new result.
