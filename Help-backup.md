# Backup from device

1. Save your progress in RealmCraft.
2. Fully close the game.
3. Check the selected headset and world ID under Worlds & backups → (…) → Device & world.
4. Click “Backup from device” and keep the Quest connected.
5. Wait for “Backed up and verified”. The new entry is selected.

The app compares SHA-256 file checksums on the Quest and Mac. It also checks whether the Quest files changed during the backup. Incomplete backups do not appear as completed library entries.

## CLOSE THE GAME FROM YOUR MAC
Worlds & backups → (…) → Device & world → Close RealmCraft on Quest runs “am force-stop”. It closes RealmCraft immediately and does NOT save the game. Save in the game first to avoid losing unsaved progress. The app asks for confirmation before stopping it.

Other actions are disabled during a transfer. Normal quitting of the Mac app is blocked while a transfer is in progress.

## INCREMENTAL TRANSFER
Companion can reuse unchanged files from a suitable independently verified backup. New and changed files are transferred. Damaged or unsuitable bases fall back to a full transfer. Source and destination checksums are still verified; this is not reduced integrity checking or a guaranteed speedup.

## Related topics

[Step-by-step setup](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-setup) · [Worlds & backups · storage](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-library) · [Create maps](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-maps)

---
Source version: **1.7.54 (76)** · [Resources/HelpArticles.json](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/blob/main/RealmCraftCompanion/Resources/HelpArticles.json)

Generated from app help. Please make changes in the linked sources.

100% vibe-coded with OpenAI Codex. AI contributor: Codex Astra.
