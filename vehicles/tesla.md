# Tesla Roadster

[All vehicles](../README.md)

![Tesla Roadster](../gallery/tesla/01.jpg)

This Tesla Roadster drives and flies in Minecraft (Fabric). On the road it does 0 to 100 km/h in 2.5 seconds and 370 km/h flat out, or 650 km/h with the boost. Press Space and the thrusters lift it off the ground. The ultra realistic paint only works with the Complementary Unbound r5.10 shader.

The Tesla Roadster comes in the **Hypercars** mod together with the other 27 cars.

<p align="center"><a href="https://github.com/cany38/Minecraft-Mods/releases/tag/cars-v1.0.0"><img src="https://img.shields.io/badge/Minecraft%2026.3-2ea44f?style=for-the-badge" alt="Hypercars for Minecraft 26.3" height="36"></a>
<a href="https://github.com/cany38/Minecraft-Mods/releases/tag/cars-1.21.11-v1.0.0"><img src="https://img.shields.io/badge/Minecraft%201.21.11-2ea44f?style=for-the-badge" alt="Hypercars for Minecraft 1.21.11" height="36"></a>
</p>

## Gallery

<p>
<img src="../gallery/tesla/02.jpg" alt="Tesla Roadster screenshot 2" width="49%">
<img src="../gallery/tesla/03.jpg" alt="Tesla Roadster screenshot 3" width="49%">
<br>
<img src="../gallery/tesla/04.jpg" alt="Tesla Roadster screenshot 4" width="49%">
<img src="../gallery/tesla/05.jpg" alt="Tesla Roadster screenshot 5" width="49%">
<br>
<img src="../gallery/tesla/06.jpg" alt="Tesla Roadster screenshot 6" width="49%">
<img src="../gallery/tesla/07.jpg" alt="Tesla Roadster screenshot 7" width="49%">
</p>

## Controls

| Key | What it does |
|---|---|
| W / S | Drive forward / brake and reverse |
| A / D | Steer on the ground and in the air |
| Space | Thrusters to lift off and fly |
| Tap W, then hold W | Boost up to 650 km/h |
| Tap S, then hold S | Hard brake while moving, reverse boost when stopped |
| H | Headlights on or off |

## Recipe

| | | |
|---|---|---|
| Diamond | **Redstone** | Diamond |
| Iron block | Iron block | Iron block |
| Obsidian | Obsidian | Obsidian |

## Features

- The HUD shows speed, boost or lift mode, thrust and health. Thrust refills while you're on the ground.
- The rear wing opens by itself above 150 km/h and folds back down when you slow down.
- Smoke comes out of the thrusters and the four rear exhausts.
- Electric motor sound
- Full cockpit with a lit centre screen, a yoke and seats
- The rear lights come on by themselves when you brake.
- GPU meshes, so the model doesn't kill your FPS
- Climbs steps and slopes up to 1 block high without jumping
- Two seats. Nobody inside takes fall, fire, lava or drowning damage, and hits from mobs or other players go to the car.
- The car has 600 health. Right click it with an iron ingot to repair it.

## Flying at chunk borders

Server motion updates don't take away your flight speed. Teleports and position corrections work as before.

If you also run [Distant Horizons](https://modrinth.com/mod/distanthorizons), the mod lowers the vanilla render distance and the requested view distance to 2 chunks while you cruise. That starts above 504 km/h with the boost on, once the world has been settled for 60 seconds and you're well clear of the ground. Slow down, come down near terrain, get out or change dimension and your normal view comes back. Your saved setting stays as it is.

Your game then draws and requests less vanilla terrain. The server still generates some of the world, and its simulation tickets and the loading corridor ahead of you stay on.

## Credits and license

The base 3D model is [The Only Tesla You Can Afford](https://sketchfab.com/3d-models/the-only-tesla-you-can-afford-e676f1bb960a4e98baa33ee813203b71) by [Halabalo067](https://sketchfab.com/Halabalo067), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was split into moving parts for Minecraft so the wheels turn and the rear wing folds, with a new cockpit, exhausts and lights added.

The mod code, physics, sounds and shaders are made by [cany38](https://github.com/cany38) ([All Rights Reserved](https://github.com/cany38/Minecraft-Mods/blob/main/LICENSE.md)). Free for personal play and social media videos/streams with a link to this repo. Selling, reuploading or modifying the mod code, physics, shaders and packaging without permission is not allowed; third-party 3D models and sounds keep their own Creative Commons licenses listed above. Car and brand names belong to their owners.

AI disclosure: mod code and documentation were written with AI assistance (OpenCode) and reviewed, built and packaged by the author; third-party 3D models and sounds keep the credits above.
