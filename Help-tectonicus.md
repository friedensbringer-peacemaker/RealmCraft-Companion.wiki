# Tectonicus · Beta

Tectonicus creates a zoomable browser map from a separate Minecraft rendering copy of your RealmCraft Overworld.

## WORKFLOW
1. Under More tools → Tectonicus, choose a local library backup.
2. On first use, allow the rendering-resource download if you own Minecraft Java.
3. Choose all saved chunks or an area around the origin and a detail level. Open Render settings beside the backup. View from selects the camera side; Elevation ranges from 30° to top-down. The standard view combines North, 90° top-down and Mirror left and right. North (−Z) is at the bottom; the left/right arrangement matches the mirrored Atlas view. Previously saved directions are retained; Use standard view selects this combination. Direction and elevation are saved for future renders and require a new render. Mirroring applies immediately to existing maps, including Open in browser. Markers and coordinates stay aligned; labels remain readable. Fast produces fewer tiles; High requires more time and storage.
4. Set up & render prepares Python if needed, Tectonicus 2.31, Java 21 and Minecraft 1.17.1 resources. Downloads are checked; the Java installer also passes signature and notarization checks. Java stays in the Companion's private tools folder.
5. The app verifies the backup, exports the Overworld, renders tiles and verifies the source again. Cancellation is available while the worker runs. Initial Python setup must finish first.
6. The map appears in the Companion, automatically framed around the exported area. The actions menu opens the browser or render folder. The information button beside Backup shows source details, the actual rendered perspective, date and limitations. The brief Next render summary describes settings for the next job. Selecting the backup again restores its last successful map; older outputs are retained.

## LIMITATIONS
Overworld and observed v9 chunk format only. Block states, orientation, fluid levels, biomes and lighting are approximate. Sign text, inventories and original entities are omitted. Unknown blocks are magenta and counted. The home marker is the export center, not your player position. This is not a playable Minecraft conversion and never writes back to Quest.

## SETUP AND TROUBLESHOOTING
Internet and several hundred MB for tools are required; large render outputs can require several GB. A dedicated Application Support folder contains tools and separate render runs. Existing maps survive failures; render.log, tectonicus.xml and world/export-manifest.json are retained in each render folder. Investigate macOS security errors; Companion does not disable Gatekeeper. Use the actions menu to check setup again. The browser preview listens only on 127.0.0.1 and stops with Companion. Nothing is published.

See also: Worlds & backups, Maps, Update Log and Backlog. Project: https://github.com/tectonicus/tectonicus

## Related topics

[Create maps](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-maps) · [Step-by-step setup](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-setup) · [Privacy & links](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-privacy)

---
Source version: **1.7.54 (76)** · [Resources/HelpArticles.json](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/blob/main/RealmCraftCompanion/Resources/HelpArticles.json)

Generated from app help. Please make changes in the linked sources.

100% vibe-coded with OpenAI Codex. AI contributor: Codex Astra.
