# Ore frequency and mining trials

Under Your world → Ore frequency, count ore blocks directly in a local backup, including hidden underground blocks. Map tools must be installed. Worlds & backups remain unchanged; measurements and trial notes are separate local research metadata.

## EXPLORE AN AREA
1. Open a backup under Maps, click Resource analysis and drag a rectangle. Shift-drag also works; Esc cancels. Companion receives dimension and inclusive X/Z bounds; Y starts at 0–255.
2. Under Explore, expand Measurement area, adjust Y if needed and Count blocks. Start with a readable 64 × 64 area. Missing chunks and read errors are not zero finds.
3. Select several materials using the colored controls. The north-up layer map has a 16-block chunk grid; its ledger compares this layer with the selected volume. Use the slider, Y field or arrows; ↑/↓ also work after focusing the map; ⌥ + scrolling over the map changes layers. Only interesting layers makes arrows skip to heights meeting the minimum selected-material count.
4. Hover or click a block for coordinates, type and ID. Clicking pins it and counts face-adjacent blocks of the same material on this layer, not a three-dimensional vein. Plan tunnel copies its starting coordinates into the planner.
5. Productive areas compares 16×16 or 64×64 tiles over the same height interval. The small map preserves geographic arrangement. Only decoded chunk rectangles are colored; violet gaps, dashed outlines and a coverage fraction mark incomplete tiles. Click a tile to prepare a closer census. Counts and fractions use actual read positions.
6. Under Distribution, compare the shared material selection as lines, a heatmap or bars for one layer. Click the chart or move the slider. Biome and denominator apply to charts and Top 3; the layer map still shows the entire selected area. Default: material blocks / all examined positions. The alternative divides by non-air blocks, including water, lava and buildings. Missing observations leave gaps; equal Top 3 rates are marked.
7. Measurements are saved locally; Export JSON saves a report. Older measurements retain their analyses but need recounting for the new layer map. Spatial storage is capped at 4,194,304 positions (for example 128 × 128 × 256). Larger regions retain counts and area comparisons; random samples have no contiguous map. Exports contain private coordinates and evidence; nothing is automatically published.

## SAMPLING AND LIMITS
Random samples select distinct chunks across spatial sectors. The seed and exact file selection remain reproducible. Results are not an area-weighted world average. Biomes use saved horizontal 4×4 column cells; vertical biomes are not inferred. Prior mining, construction and older generation affect measurements. No saved Nether chunks means no coverage, not no Nether ores.

## MINECRAFT REFERENCE
The offline catalog contains version-pinned Java 1.17.1 and 1.21.1 data with sources. Version 1.17.1 shares the numerical Overworld height range. Modern heights can use equal Y values, full-range scaling or a custom offset. All transfers remain unconfirmed hypotheses. Attempts per chunk and size parameters are not guaranteed ore counts. Bedrock differences are discussed, but not supplied as a fully verified Bedrock dataset.

## MINING TRIALS
1. Define trial ID, game version, biome, first block, direction and length/width/height. Expand or copy the tailored procedure; choose the route before looking at the ore map.
2. Label a dedicated empty chest with the trial ID, place it outside the volume and create a before backup.
3. Excavate the fixed tunnel only. Count ore blocks inside it; exclude walls, followed veins and drops. Record existing caves and obstructions.
4. Deposit the yield separately, save and create the after backup. Choose after at the top and before from the same world in the trial section.
5. Check tunnel before/after counts non-air → air inside the volume. Remaining blocks, other changes, unknown blocks and missing chunks prevent automatic acceptance as a complete trial.
6. Explicitly associate the trial chest. Sign text and item deltas are supporting evidence; negative deltas remain visible. Items are never converted to ore block counts.
7. Save manual counts or complete comparison counts. Blank means unrecorded; 0 is a confirmed zero find. Only explicitly completed, non-overlapping trials are analyzed. Edits create new revisions.

## RESULTS BY HEIGHT
Rate = sum of ore blocks / sum of actually excavated non-air blocks. Pooling requires matching world, dimension, game version, biome and height band. Two-block-high tunnels form a two-layer band. Individual-run ranges are not confidence intervals. Veins produce dependent observations; zero finds do not prove impossibility. Several separated preselected locations per height band improve evidence.

See also: Worlds & backups, Maps and Statistics · Beta.

## MORE DETAIL
Analysis presets explains reusable settings. Ore layers in 3D covers slice depth, large view, camera presets, PNG export and measured spatial connectivity. A 2D click counts connectivity only on that layer; the 3D check may extend beyond it.

## TRIAL TRANSITIONS
Unsaved trial changes are indicated. Before switching backup, workspace or trial, or starting a new trial, choose save, discard or cancel. A failed save does not replace your draft.

## ADDITIONAL SECTIONS
Explore starts with the bounded region. Random spatial sample expands the additional measurement method and its limits. Under Mining trials, expand 2 · Before / after and 3 · Finds & research journal when needed. Saved trial results contains the results. Expanding or collapsing does not save a trial; use Save trial.

## Related topics

[Ore layers in 3D](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-ore3D) · [Analysis presets](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-orePresets) · [Create maps](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-maps) · [Statistics · Beta](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-statistics)

---
Source version: **1.7.59 (81)** · [Resources/HelpArticles.json](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/blob/main/RealmCraftCompanion/Resources/HelpArticles.json)

Generated from app help. Please make changes in the linked sources.

100% vibe-coded with OpenAI Codex. AI contributor: Codex Astra.
