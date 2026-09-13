# Create maps

1. Back up your world in Worlds & backups or import an existing backup. A connected Quest is not required for maps.
2. Open Maps and choose a savegame by name, date and time.
3. If tools are missing, click Install map tools. The app downloads its own Python runtime from Astral/GitHub and NumPy and Pillow from PyPI, verifies the Python download and tests the tools. Internet is required, but no administrator password or existing Python installation. The same button is available under Settings → Device setup. Existing Python installations are unchanged.
4. Start with Origin ±128 blocks. Larger choices are ±256, ±512, ±1024, ±2048 and All saved chunks. Large worlds need more time and free disk space.
5. Click Generate map. The backup is checked for integrity before and after rendering. Maps are stored separately from savegames in the Companion data folder.
6. Click the compass to rotate 90°, or Shift-click to reverse. Right-click the compass to face north. Option/Alt + scroll rotates in 90° steps. The map remembers orientation and mirroring. With the map focused, Q/E rotate and R resets north.
7. Drag to pan, scroll to zoom or search X/Z coordinates. Switch between terrain, height map, surface and individual Y levels. Nether appears only when saved data is available.
8. Open in browser uses your default browser. Show in Finder in the actions menu reveals the map folder; share the complete map folder because its images and data are required. Use the browser view to export marked places as JSON.

## ATLAS PREVIEW
This feature integrates an independent snapshot of the parallel Realmcraft Atlas project. It reads saved chunks and uses schematic colors. It is not a live map or an exact reproduction of game graphics. Unknown blocks and damaged chunks are identified. The last map is reopened for each savegame, area and language. Generating again creates a new map folder. Remove unneeded maps in Finder; savegames are stored separately.

See Route planning & navigation · Beta for measurements, route candidates and agent handoff.

## 3D · BETA
The 3D button opens the experimental spatial view. For a selected place, use Here in 3D · Beta. This also uses only saved, processed chunks; unknown blocks or missing data can differ.

## MARK OWNED CHESTS
Open the chest-ownership area selector, drag a rectangle on the map and review the count. Mark the included chests as owned or remove ownership. Selection applies across all heights in the current dimension, including chests hidden by marker filters. Green rings show owned chests.

The rectangle is not a permanent claim area. Mark new chests again later. Ownership is a local annotation for Conversation and AI export, not a game-world change.

## CONTINUE WORKING
Background maps explains cancellation, completion notices and optional macOS notifications. See Portal pairs for recorded portal connections and Nether Metro for confirmed rail journeys.

## EXTRA OPTIONS
Completion notifications… in the actions menu opens macOS notification settings. Opening it does not enable notifications; separate permission is still required.

## SOURCE AND AREA
Backup and Area share a row when space permits and stack in narrow windows. The compact map title uses the selected backup’s readable name. The information button beside Backup opens Source and map information with technical identifiers; the saved data remains explicitly not live. Completion notifications… in the actions menu opens optional completion messages.
Setup contains timing examples for Small (±128), Full and intermediate areas. Historical rendering times exclude additional checks and are not a promise for this run.

## CACHE AND EXPORT DESTINATION
Clear map cache… in the actions menu clears the reusable computation cache after confirmation. It is unavailable during a map job; the next render may take longer. Map export settings… selects the destination for navigation Markdown, independently of the general AI export. Every export creates a new file; macOS handles cloud syncing.

## Related topics

[Background maps](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-backgroundMaps) · [Route planning & navigation · Beta](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-navigation) · [Ore frequency and mining trials](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-ores) · [Portal pairs · observation & planning](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-portals) · [Step-by-step setup](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-setup)

---
Source version: **1.7.59 (81)** · [Resources/HelpArticles.json](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/blob/main/RealmCraftCompanion/Resources/HelpArticles.json)

Generated from app help. Please make changes in the linked sources.

100% vibe-coded with OpenAI Codex. AI contributor: Codex Astra.
