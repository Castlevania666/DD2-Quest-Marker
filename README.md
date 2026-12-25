# Quest Marker (Side Quest Map Markers) — Dragon's Dogma 2 Dynamic Map Markers (REFramework Mod)

<p align="center">
  <img src="media/cover.jpg" alt="Quest Marker — Side Quest Map Markers for Dragon's Dogma 2" width="100%" />
</p>

**Side Quest Map Markers (v2.5.0)** is a standalone **Dragon's Dogma 2** **REFramework** mod that displays native map markers for available side quests whenever you don't have an active quest tracked in your Journal — *100% dynamic, lightweight, and JSON-free*.

*Discover the side quests you might otherwise miss.*

**Download:** Grab `SideQuestMapMarkers_v2.5.0_Fluffy.zip` and verify integrity with `MANIFEST_v2.5.0_SHA256.json` in the **Releases → `v2.5.0`** section.

---

<p align="center">
  <img src="media/map_markers.png" alt="In-game world map showing available side quest markers" width="90%" />
</p>

---

## ⚔️ Why I Created This Mod

While playing *Dragon's Dogma 2*, I realized I was approaching the endgame having barely discovered many of its side quests.

The problem? The game often gives you very little indication of **where new side quests can be started**. Even familiar NPCs may offer new quests later, without any obvious reason to revisit them.

I wanted to explore and discover content without constantly searching online for guides. **So I created Side Quest Map Markers.**

The mod displays native map markers for side quests currently available to start, using the game's own quest system.

**Explore more. Miss less. No walkthroughs required.**

---

## ⚠️ Important: How to Display the Markers

**You must have no quest actively selected for tracking in your Journal.**  
The game prioritizes tracked quest objectives and hides additional side quest markers while one is selected.

### What to Do
1. Open your **Quest Journal**.
2. Find any quest currently selected for tracking.
3. **Deselect / untrack all active quest markers.**
4. Open the world map to see the available side quest locations.

**Allowed:**
- Multiple accepted quests in your Journal.
- Unfinished quests.
- Quests with no active tracking marker.

**Not Allowed:**
- Any quest currently selected for tracking.
- Any active quest objective marker.

**You do NOT need to abandon, remove, or complete your quests!** Simply deselect their tracking markers.  
*This is intended behavior of the game's native quest marker system, designed to prevent map clutter and confusion, not a malfunction of the mod.*

---

## ✨ Main Features

### Native Map Integration
- Shows markers for side quests currently available to start.
- Uses the game's original quest marker system.
- Automatically updates as quest availability changes.
- Hides additional markers when another quest is tracked.

### Dynamic Runtime Detection
- **100% standalone:** No Quest Tracker or external JSON files required.
- Reads live quest data through **REFramework**.
- Uses native runtime structures including `QuestCatalogDict`, `CharacterManager`, and `NPCManager`.
- No manually maintained external quest database.

### Intelligent Quest Filtering
- **Dead NPC Protection:** Avoids markers when all known quest givers are dead or unavailable.
- **Failed Quest Filtering:** Excludes failed, canceled, or closed quests.
- **Availability Detection:** Displays quests only when their required conditions are satisfied.

### Performance & Stability
- Optimized runtime reflection caching.
- Controlled refresh intervals to reduce unnecessary processing.
- Native marker lifecycle management.
- Improved cache recovery and quest detection.
- Compatible with **Fluffy Mod Manager**.

### Optional Menu Features (`REFramework > Script Generated UI > Side Quest Map Markers`)
- **Alternative DLC world-map markers (experimental):** Optional rendering route for DLC quests and encounters when native markers are not visible.
- **Show quest names on world map (experimental):** Applies localized quest titles to hovered world-map icons via `app.ui040205.setupIconName` (joining multiple quests at one location with `" / "`).
- **Show repeatable encounters (non-journal):** Enables supported random and DLC cyclic encounters (OFF by default).
- **Force Refresh & Quests Without Markers:** Rebuild marker targets or inspect unresolved/gated quests for bug reports.

---

## Latest Changelog (`v2.5.0`)
- Fixed a premature marker for **Quilt Me Down with a Feather** (Aymond): the prerequisite gate now checks the quest's internal waiting step (`50040:2607397683`) in addition to completing **The Stranger in the Snowfield**, preventing the marker from appearing before Aymond arrives in Norgan.
- Fixed world-map hover labels when **Show quest names on world map** is enabled: added an isolated hook on `app.ui040205.setupIconName` so hovered quest markers display the actual localized quest title (joining multiple quests at the same spot with ` / `) instead of the native fallback label (*Seeker's Token*).

---

## Requirements
- **Dragon's Dogma 2**
- **REFramework** — **the ONLY requirement.**

---

## Installation

### Fluffy Mod Manager (Recommended)
1. Download `SideQuestMapMarkers_v2.5.0_Fluffy.zip` from **Releases → `v2.5.0`**.
2. Drop it into your Fluffy Mod Manager `Games/DragonsDogma2/Mods/` folder, disable any previous version, enable **Side Quest Map Markers**, and restart the game.

### Manual Installation
1. Install **REFramework**.
2. Extract `reframework/autorun/SideQuestMapMarkers.lua` from `SideQuestMapMarkers_v2.5.0_Fluffy.zip` into:
   ```text
   [Game Directory]/reframework/autorun/SideQuestMapMarkers.lua
   ```
3. Keep only **one** active copy of the script (do not install both manually and via Fluffy) and launch the game.

**Remember:** Deselect all active quest tracking markers before checking the world map.

---

## Frequently Asked Questions

**Why don't I see any side quest markers?**  
Make sure **NO QUEST IS SELECTED FOR TRACKING** in your Journal. Accepted quests can remain in your Journal — only their active tracking markers must be disabled. Also, markers only appear for quests currently available to start.

**Does it work with DD2 Dark Arisen?**  
Yes (DLC support remains provisional). Some event-triggered side quests may not appear if their availability cannot be detected through the runtime system.

**Does it require Quest Tracker or JSON files?**  
No. The mod is completely independent and reads quest information directly from the game engine.

**Does it affect performance?**  
The script uses caching and controlled update intervals to minimize runtime overhead. Performance may vary depending on your game environment and installed mods.

**Is this mod related to Quest Tracker?**  
No. These are separate, independent projects. *Side Quest Map Markers* focuses exclusively on native map markers for available side quests.

---

## Testing & Feedback
Community testing is welcome via **GitHub Discussions / Issues**! If you discover missing markers, markers appearing for completed/failed quests, incorrect locations, or compatibility issues, please report the quest name, game progression, and mod version.

---

## My Other Mods for Dragon's Dogma 2
- **[Smart Difficulty](https://github.com/Castlevania666/DD2-Smart-Difficulty)** — Prevents late-game invulnerability by adding dynamic level-based health and damage floors, boss physical impacts, and optional Bestiary compatibility.
- **[Rift's Promise — Main Pawn Romance & Narrative Expansion](https://github.com/Castlevania666/DD2-Rifts-Promise)** — Dynamic Main Pawn affinity, multi-chapter branching romance/friendship questline, 41 moral reflections, and Standalone Pawn Chronicle (`F7`).

---

## Legal Notice, Permissions & Independent Development

**Copyright © 2026 Castlevania666 — All Rights Reserved.**

> **Usage & Permissions Notice:** This mod was created primarily for my own personal use and shared with the community purely out of public utility. Due to past experiences regarding permissions and modding disputes, **I DO NOT grant permission to any other modders or creators to copy, modify, redistribute, reupload, or use any part of this code/material in their own projects.** This work is provided "as-is" for players to enjoy, but its material remains strictly off-limits for reuse.

- No code, assets, or external mod scripts are distributed in this archive.
- The script interacts with **REFramework** and standard *Dragon's Dogma 2* / RE Engine runtime classes.
- Constructive feedback and legitimate technical concerns are welcome; harassment, knowingly false accusations, or abusive messages will be blocked and reported.
- See [`LICENSE`](LICENSE) for full terms.
