# Assistant instructions · Skills

Open More tools → Assistant instructions. The central library contains reusable instructions for world assistance, savegame work, help maintenance and Companion development.

## EDIT AND VERSION
New skill creates your own instructions. Edit / Rename changes the title, description, instructions and additions. Each save of an existing skill preserves its previous state in Version history. Inspect an earlier state and restore it as a new version. Archiving removes a skill from active selection; deleting also removes its local history.

## IMPORT AND EXPORT
The top actions menu (…) imports Markdown or a skill package and exports the entire library. Each skill's actions menu exports SKILL.md or a package with versions and duplicates the skill. Packages include skill notes and history but exclude the personal profile. Matching IDs create import copies and preserve existing skills. Markdown imports instructions without history. Importing instructions does not execute them.

## LANGUAGES AND LOCAL TRANSLATION
Bundled skills include German and English; the view follows the app language. Switch language versions in the editor. Export German, English or both in one Markdown document; JSON packages contain all available languages and their history.

Translate from other language with local Qwen creates a draft from the other version. Start LM Studio with Qwen3.5-4B and its local server on port 1234. Long skills may need a larger context; inputs up to 18 KB are accepted. The result replaces the visible editor draft. Check meaning, numbers and commands before saving. Cancellation or a model error preserves the existing text. Manual translation remains available without a server; there is no cloud fallback.

## USE WITH AGENTS
Use for AI export selects the skill in AI export. Alternatively, copy Markdown or pass SKILL.md to an agent. Automatic recognition depends on the agent. Development skills work without a world export. Personal context is a separate opt-in in AI export.

## PUBLIC DOCUMENTATION
The bundled RealmCraft public documentation skill describes how an agent refreshes the GitHub wiki from app help and creates new screenshots only in an isolated demo profile. Copy or export it like other instructions. Open project wiki is available in the options menu. The skill does not publish automatically; an agent needs the appropriate task and tools.

## Related topics

[AI export](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-aiExport) · [Help from an agent](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/wiki/Help-agent)

---
Source version: **1.7.54 (76)** · [Resources/HelpArticles.json](https://github.com/friedensbringer-peacemaker/RealmCraft-Companion/blob/main/RealmCraftCompanion/Resources/HelpArticles.json)

Generated from app help. Please make changes in the linked sources.

100% vibe-coded with OpenAI Codex. AI contributor: Codex Astra.
