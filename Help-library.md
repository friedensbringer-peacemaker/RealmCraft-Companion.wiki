# Worlds & backups · storage

Under Your world → Worlds & backups, backups are grouped by world with newer backups first within each world. Select an entry and check its world name, ID and date. Search helps you find entries.

## ACTIONS
The (…) menu contains Rename, Show in Finder, ZIP export, restore and library actions. Delete savegame asks for confirmation and moves the selected entry to the Mac Trash. It does not delete a Quest world.

## DATES AND TIMES
The backup date identifies the backup or import. Last file change is the latest modification time among the world files. App-created ZIPs can preserve their original backup date; other imports use the import time.

## STORAGE FOLDER
Use Settings → Device setup → All settings to change the storage folder. Existing entries can be copied and verified; the previous folder remains intact. Disable copying to open a different existing library.

The default location is ~/Library/Application Support/RealmCraftLibrary/Savegames.

## SAVE DISK SPACE
### Backup & storage status
Savegame details inspect actual file storage. Optimized means every file uses the shared storage pool; Partially optimized applies to some files. Expand the shared-files list and click a snapshot to select it.

Hard links do not create dependencies on another savegame: each complete snapshot survives deletion of other snapshots. Editor provenance is shown separately and is not required for restoration. Missing files or symbolic links produce an unavailable status. This inspection does not replace SHA-256 content verification.

Cloud status searches library ZIP archives in the configured cloud backup folder and compares this snapshot's manifest. Reveal a match in Finder. Archive contents and provider upload are not reverified by this check. No match only means no matching library archive was found there. RealmCraft / Meta online saves remain unknown because Companion does not connect to those services. Use Check status again after changes.

Optimize storage verifies backups and stores identical file contents only once while retaining each backup's normal folder structure. New backups can also use this deduplicated storage. It reduces local disk use but does not automatically make device imports incremental or faster.

Do not edit world files directly inside the library: identical files may be shared across backups. Use the editor to create a separate copy or import a separately modified world as a new entry. Use the full-library ZIP export for an external archive.

## Related topics

[Backup from device](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-backup) · [Restore Mac → Quest](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-restore) · [ZIP & sharing](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-zip) · [Data timing & saving](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-dataScope)

---
Source version: **1.7.59 (81)** · [Resources/HelpArticles.json](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/blob/main/RealmCraftCompanion/Resources/HelpArticles.json)

Generated from app help. Please make changes in the linked sources.

100% vibe-coded with OpenAI Codex. AI contributor: Codex Astra.
