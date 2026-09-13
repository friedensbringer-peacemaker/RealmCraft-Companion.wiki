# Route planning & navigation · Beta

In Maps, plan a route candidate from saved surfaces. An agent can read the exported instructions; Companion does not track your position in the game.

## PLAN A ROUTE
1. Generate the map for a backup. Open Measure and set start A and destination B.
2. Inspect distance and surface profile. The measurement line is not yet a walkable route.
3. Open Navigation & AI export. Choose Walking only, Walk + boat or Walk + boat + minecart. Optionally enable Nearby POIs · 250 blocks.
4. Click Plan English navigation. The search uses saved surfaces, elevation changes and modeled travel time. Missing sections are not filled in as safe connections.
5. Check the candidate in-game. Boats and minecarts must be available; rail connectivity, power, doors, tunnels and clearance are unverified. Intermediate waypoints and automatic round-trip optimization are not implemented.

## SHARE
Copy navigation puts the complete briefing on the clipboard. Save navigation Markdown creates a file. Save to iCloud uses a separate remembered navigation folder; choose it under Settings → Map export or in the Maps actions menu. Every export creates a new file. Cancelling the folder picker does not discard the route.

Use in AI export stores the candidate for this backup. Select the same savegame in AI export, enable Include English navigation · Beta and generate context again. Local Qwen cue selection is optional and highlights supplied references only; it does not invent a route.

## WITH A VOICE AGENT
The English briefing first confirms destination, dimension, current X/Y/Z coordinates and facing. Spoken sections target about 75 route blocks, normally 50–100; critical areas are grouped into shorter sections. Exact turns and coordinates remain available as references. Confirm section arrival before the agent continues. A section endpoint is not permission to cut straight across terrain.

POIs are optional orientation cues within 250 horizontal blocks of a route step, not verified intermediate destinations. Stop and replan when obstacles, coordinates or the destination differ. Elapsed time is not a position measurement.

See also Create maps, AI export and Manage skills.

## Related topics

[Create maps](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-maps) · [Metro journeys · resume & export](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-metroJourneys) · [AI export](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-aiExport)

---
Source version: **1.7.54 (76)** · [Resources/HelpArticles.json](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/blob/main/RealmCraftCompanion/Resources/HelpArticles.json)

Generated from app help. Please make changes in the linked sources.

100% vibe-coded with OpenAI Codex. AI contributor: Codex Astra.
