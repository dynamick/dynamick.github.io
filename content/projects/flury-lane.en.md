---
title: "Flurry Lane"
description: "A relaxing 3D isometric game made for Christmas: clear the snow from the neighbourhood, chain combos up to 10× and upgrade your snow plow. Graphics and audio are generated in the browser, with no external assets."
weight: 5
image: "images/projects/flury-lane/hero-crossing.jpg"
tags: ["TypeScript", "React", "Three.js", "Vite", "Tailwind CSS", "Web Audio API"]
external_url: "https://flury-lane.dynamick.it/"
repo: "https://github.com/dynamick/Flury-lane"
---

Flurry Lane is a 3D isometric game set at sunset among porphyry streets, brick houses, wooden benches and warm lanterns. The player drives a snow plow and carves through the snow in real time: the more road you clear in a row, the higher the combo multiplier climbs.

The snow is a 3D grid that sinks under the blade and piles up along the edges of the road. The audio engine is a procedural synth built on the Web Audio API: the sound follows the snow actually cleared, and the musical scale rises with the combo.

## How to play

- **Districts.** To reach the next turn you need at least 85% of the street cleared; reaching 98% earns the Spotless Street bonus. From the fourth turn on, the game continues with endless winter cycles.
- **Garage.** The coins you collect buy five upgrades (blade, engine, turbo, combo timer and heated edge), each with five levels. Every level also changes the snow plow's 3D model.
- **Local saving.** Coins, records and upgrades stay in the browser, with no account needed.

## Gallery

![Lantern Park Square with snow piles and hot chocolate to collect](/images/projects/flury-lane/lantern-square.jpg)

![The upgraded snow plow in the Flurry Lane garage](/images/projects/flury-lane/garage-plow.jpg)

## Status

The game is online and playable in the browser, including on touch devices.
