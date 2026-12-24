# Star Destroyer

[All vehicles](../README.md)

![Star Destroyer](../gallery/stardestroyer/01.jpg)

A Star Destroyer you can fly in Minecraft (Fabric). It's 400 blocks long, hovers by itself and seats four. It has 10,000 health, turbolasers, a main laser and a hyperspace jump.

The Star Destroyer is its own mod.

<p align="center"><a href="https://github.com/cany38/Minecraft-Mods/releases/tag/stardestroyer-v1.0.0"><img src="https://img.shields.io/badge/Minecraft%2026.3-2ea44f?style=for-the-badge" alt="Star Destroyer for Minecraft 26.3" height="36"></a>
<a href="https://github.com/cany38/Minecraft-Mods/releases/tag/stardestroyer-1.21.11-v1.0.0"><img src="https://img.shields.io/badge/Minecraft%201.21.11-2ea44f?style=for-the-badge" alt="Star Destroyer for Minecraft 1.21.11" height="36"></a>
</p>

## Gallery

<p>
<img src="../gallery/stardestroyer/02.jpg" alt="Star Destroyer screenshot 2" width="49%">
<img src="../gallery/stardestroyer/03.jpg" alt="Star Destroyer screenshot 3" width="49%">
<br>
<img src="../gallery/stardestroyer/04.jpg" alt="Star Destroyer screenshot 4" width="49%">
<img src="../gallery/stardestroyer/05.jpg" alt="Star Destroyer screenshot 5" width="49%">
<br>
<img src="../gallery/stardestroyer/06.jpg" alt="Star Destroyer screenshot 6" width="49%">
<img src="../gallery/stardestroyer/07.jpg" alt="Star Destroyer screenshot 7" width="49%">
<br>
<img src="../gallery/stardestroyer/08.jpg" alt="Star Destroyer screenshot 8" width="49%">
<img src="../gallery/stardestroyer/09.jpg" alt="Star Destroyer screenshot 9" width="49%">
</p>

## Features

- One block is 4 m, so the ship is at 1:4 scale. The source model is 880 x 447.8 x 1,603.2 m.
- Top speed is 250 km/h. Repulsorlifts keep the ship in the air, and it's heavy, so turns are slow.
- Whoever boards first is the pilot. Gunners control the small turbolasers. Passengers can walk around on the hull and glide off safely.
- The pilot's main laser charges up and then plays a cinematic firing sequence. Turbolaser hits send out a shockwave and leave craters.
- Double tap W to open the hyperspace map and pick a destination, in another dimension too if you like. The jump costs 1 coal block. Press S while it's charging to cancel and you get the coal block back.
- Right click switches the binocular scope on and off. The pilot opens the fuel and loading menu with E.
- The ship has its own renderer, which culls it and lowers the detail with distance.
- I synthesised every sound myself, including the reactor, repulsors, engines, turbolasers, hyperspace and wind.

## Flying at chunk borders

The ship keeps updating at chunk borders while someone is on board, nested seats included. Server motion updates don't take away your flight speed. Hyperspace teleports and position corrections work as before.

If you also run [Distant Horizons](https://modrinth.com/mod/distanthorizons), the mod lowers the vanilla render distance and the requested view distance to 2 chunks while you cruise. That starts above 180 km/h, once the world has been settled for 60 seconds and you're well clear of the ground. Slow down, come down near terrain, get off or change dimension and your normal view comes back. Your saved setting stays as it is.

Your game then draws and requests less vanilla terrain. The server still generates some of the world, and its simulation tickets and the loading corridor ahead of you stay on.

## Credits and license

The base 3D model is [Star Wars: Imperial II Star Destroyer](https://sketchfab.com/3d-models/star-wars-imperial-ii-star-destroyer-b8bd2d35f7604670ab85242c06c6d280) by [Daniel](https://sketchfab.com/DanielAndersson), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was converted into multi-part GPU meshes and collision hull data for Minecraft. "Star Wars", the Imperial-class Star Destroyer and related marks are trademarks of Lucasfilm Ltd.; this is a non-commercial fan project, not affiliated with or endorsed by Lucasfilm or Disney.

The sound effects are fully synthesised by the author; see `SOUND-CREDITS.md` inside the jar.

Mod code, physics, shaders and packaging are by [cany38](https://github.com/cany38) ([All Rights Reserved](https://github.com/cany38/Minecraft-Mods/blob/main/LICENSE.md)). Free for personal play and social media videos/streams with a link to this repo. Selling, reuploading or modifying the mod code, physics, shaders and packaging without permission is not allowed; third-party 3D models and sounds keep their own Creative Commons licenses listed above. Vehicle and brand names belong to their owners.

AI disclosure: mod code and documentation were written with AI assistance (OpenCode) and reviewed, built and packaged by the author; third-party 3D models and sounds keep the credits above.
