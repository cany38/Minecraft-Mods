# Hypercar Aircraft

[All vehicles](../README.md)

![Hypercar Aircraft](../gallery/aircraft/01.jpg)

The B-2 Spirit, F-16 Block 60 and F-22 Raptor in one mod for Minecraft (Fabric). Each aircraft has its own items, blocks, models and sounds, and all three fire the same Missile. The mod id is `hypercar_aircraft`, and it also provides `b2`, `f16` and `f22`.

Hypercar Aircraft is its own mod.

<p align="center"><a href="https://github.com/cany38/Minecraft-Mods/releases/tag/aircraft-v1.0.0"><img src="https://img.shields.io/badge/Minecraft%2026.3-2ea44f?style=for-the-badge" alt="Hypercar Aircraft for Minecraft 26.3" height="36"></a>
<a href="https://github.com/cany38/Minecraft-Mods/releases/tag/aircraft-1.21.11-v1.0.0"><img src="https://img.shields.io/badge/Minecraft%201.21.11-2ea44f?style=for-the-badge" alt="Hypercar Aircraft for Minecraft 1.21.11" height="36"></a>
</p>

## Gallery

### F-22 Raptor

<p>
<img src="../gallery/aircraft/22.jpg" alt="F-22 Raptor screenshot 1" width="98%">
<br>
<img src="../gallery/aircraft/04.jpg" alt="F-22 Raptor screenshot 2" width="49%">
<img src="../gallery/aircraft/05.jpg" alt="F-22 Raptor screenshot 3" width="49%">
<br>
<img src="../gallery/aircraft/06.jpg" alt="F-22 Raptor screenshot 4" width="49%">
<img src="../gallery/aircraft/16.jpg" alt="F-22 Raptor screenshot 5" width="49%">
</p>

### F-16 Block 60

<p>
<img src="../gallery/aircraft/02.jpg" alt="F-16 Block 60 screenshot 1" width="98%">
<br>
<img src="../gallery/aircraft/08.jpg" alt="F-16 Block 60 screenshot 2" width="49%">
<img src="../gallery/aircraft/09.jpg" alt="F-16 Block 60 screenshot 3" width="49%">
<br>
<img src="../gallery/aircraft/10.jpg" alt="F-16 Block 60 screenshot 4" width="49%">
<img src="../gallery/aircraft/17.jpg" alt="F-16 Block 60 screenshot 5" width="49%">
</p>

### B-2 Spirit

<p>
<img src="../gallery/aircraft/21.jpg" alt="B-2 Spirit screenshot 1" width="98%">
<br>
<img src="../gallery/aircraft/12.jpg" alt="B-2 Spirit screenshot 2" width="49%">
<img src="../gallery/aircraft/14.jpg" alt="B-2 Spirit screenshot 3" width="49%">
<br>
<img src="../gallery/aircraft/13.jpg" alt="B-2 Spirit screenshot 4" width="49%">
<img src="../gallery/aircraft/18.jpg" alt="B-2 Spirit screenshot 5" width="49%">
</p>

### Missile

<p>
<img src="../gallery/aircraft/23.jpg" alt="Missile explosion" width="98%">
</p>

[All aircraft photos](../gallery/aircraft)

## Features

- The B-2 stealth bomber seats three, the F-16 seats two and the F-22 seats one. The gunner in the back of the F-16 has a separate HUD.
- The B-2 and F-16 do 1,050 km/h in level flight and 1,200 km/h in a dive. The F-22 does 1,500 km/h and 1,700 km/h, and it rolls and pitches harder.
- G folds the landing gear in and out. All three have a full cockpit HUD.
- You craft the missiles yourself and can carry 32, loaded 4 at a time. Left click fires and R reloads. They fly at 500 km/h, you can aim up to 1,400 blocks away, and you can launch one every half second.
- One coal block lasts 5 minutes (6,000 ticks) at full throttle. The pilot refuels from the load menu on E, or by hand when the tank is empty.
- Each aircraft has 800 health. Landing on the belly or with the gear up scrapes it and can blow it up. A crash at high speed breaks the blocks in its path.
- Distance LODs, separate shading for each material, and chunks that load around the aircraft while you fly
- Flight sounds edited into layers from CC0 recordings, and missile sounds for launch, flight and explosion

## Flying at chunk borders

All three aircraft keep updating at chunk borders while someone is on board, nested seats included. Server motion updates don't take away your flight speed. Teleports and position corrections work as before.

If you also run [Distant Horizons](https://modrinth.com/mod/distanthorizons), the mod lowers the vanilla render distance and the requested view distance to 2 chunks while you cruise. That starts above 504 km/h, once the world has been settled for 60 seconds and you're well clear of the ground. Slow down, come down near terrain, get out or change dimension and your normal view comes back. Your saved setting stays as it is.

Your game then draws and requests less vanilla terrain. The server still generates some of the world, and its simulation tickets and the loading corridor ahead of you stay on.

## Credits and license

The base B-2 Spirit model is [B2](https://sketchfab.com/3d-models/b2-95e17d9e023d41a29e8e6d9e0598a434) by [CloudHubOmniTeam](https://sketchfab.com/cloudhub), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was split into articulated parts (airframe, canopy, doors, landing gear), given distance LODs, a shared texture atlas, per-material surface classes and item models.

The base F-16 Block 60 model is [F16 UAE](https://sketchfab.com/3d-models/f16-uae-0b6fb2556a81434687066af8e65661ae) by [Vojkan](https://sketchfab.com/vojce), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was split into articulated parts (landing gear, doors, canopy), scaled and adapted for Minecraft flight physics.

The base F-22 Raptor model is [F22](https://sketchfab.com/3d-models/f22-3f5682a7d46d4aa99d145d26258dee73) by [asarpansar92](https://sketchfab.com/asarpansar92), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was split into articulated parts (landing gear, doors, canopy), scaled and adapted for Minecraft flight physics.

The sound layers are CC0 1.0 recordings edited into layers by canyi (cany38) for this mod; see `CREDITS.txt` and `SOUND-CREDITS.md` inside the jar.

Mod code, physics, shaders and packaging are by [cany38](https://github.com/cany38) ([All Rights Reserved](https://github.com/cany38/Minecraft-Mods/blob/main/LICENSE.md)). Free for personal play and social media videos/streams with a link to this repo. Selling, reuploading or modifying the mod code, physics, shaders and packaging without permission is not allowed; third-party 3D models and sounds keep their own Creative Commons licenses listed above. Vehicle and brand names belong to their owners.

AI disclosure: mod code and documentation were written with AI assistance (OpenCode) and reviewed, built and packaged by the author; third-party 3D models and sounds keep the credits above.
