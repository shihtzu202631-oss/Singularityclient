# Singularity Client (Fabric, Minecraft 1.21.11)
Build (needs JDK 21): `./gradlew build` (Windows: `gradlew build`)
Put `build/libs/singularity-client-1.0.0.jar` and Fabric API into `mods`.
- Right Shift opens the client menu.
- Custom cape: make `config/singularity/capes/<name>/` with PNG frames (64x32 layout, any multiple), named 00.png, 01.png..., then press Reload capes.
- Frame speed: `frameMs` in `config/singularity/config.json`.
- Capes are visible only to you.
