# BiomeRTP 1.1.0 — Paper 1.21.11

Single-plugin random teleport system with an inventory GUI, commands, five destination worlds,
and five independent queues. No RTP cooldown.

## Destinations
- Mushroom Fields -> configured `worlds.mushroom`
- Plains -> configured `worlds.plains`
- Desert -> configured `worlds.desert`
- The End -> configured `worlds.end`
- Badlands -> configured `worlds.badlands`

## Multiverse-Core compatibility
BiomeRTP uses Paper/Bukkit's normal loaded-world API and exact configured world names. It does
not require Multiverse-Core classes or a hard dependency. Multiverse-Core can create/manage
the worlds; make sure each destination world is loaded and put its exact name in `config.yml`.
`softdepend: [Multiverse-Core]` declares optional compatibility.

## Commands
- `/rtp` — open GUI
- `/rtp <destination>` — join that destination's queue
- `/rtpqueue <destination>` — same queue entry point
- `/rtpqueue status` — show current queue position
- `/rtpqueue leave` — leave your current queue
- `/rtp reload` — reload config (admin)

Only one queue entry per player at a time. Each destination has its own queue, so a player in the
Mushroom queue does not block the Plains queue. There is no cooldown.

## Build
Requires Java 21 and Gradle 8.10+:
```bash
gradle build
```
The JAR is created at `build/libs/BiomeRTP-1.1.0.jar`.

Alternatively, push this project to GitHub and run Actions -> Build BiomeRTP. Download the
`BiomeRTP-plugin` artifact.

## Install
1. Put the JAR in the Paper server's `plugins` folder.
2. Start the server once.
3. Edit `plugins/BiomeRTP/config.yml` with exact world names from your Multiverse setup.
4. Ensure each destination world is loaded; restart or run `/rtp reload`.
5. Use `/rtp` to open the menu.

## Important notes
- The project is source code plus a GitHub Actions build workflow; it is not a precompiled JAR.
- Safe-location checks verify the exact biome at the surface and a two-block passable landing
  space, avoid liquids and several hazardous floor blocks, and respect the world border.
- Candidate chunks may be generated as part of the world's normal terrain lookup. Test first on
  a staging server and back up your worlds.
- The End destination expects the configured End world to contain the `THE_END` biome at a
  suitable surface location.
