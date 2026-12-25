# 💾 GTA VI Port Save Editor — Cash, Stats & Unlocks

### 🌴 Save Tool | Backup, Edit, Verify | Windows PC (port build)

<p align="center">
  <strong>💾 GTA VI PORT SAVE EDITOR 💾</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="GTA VI Port Save Editor Download" width="520">
  </a>
</p>

<p align="center">
  <sub>Download count: 869+</sub>
</p>

<p align="center">
  <strong>Cash Editing • Stat Values • Vehicle Unlocks • Backup &amp; Verify</strong>
</p>

## 🔥 Overview

On a port with no mod loader, a save editor is the only way to change something permanently. A trainer holds a value for a session; a save editor writes it into the file, and the change is still there after a restart, a mission or a reload. For a story game that is the more useful shape — cash for a garage, a stat you would rather not grind, a vehicle that has to be called in rather than found.

The tool works on the save file of the port build directly: it locates the save folder, takes a timestamped backup, exposes the categories it can safely touch and writes a new file. Cash is a plain figure, stats are individual records, and vehicles are an unlock list rather than a spawn list — the distinction matters, because an unlock survives and a spawn does not. Every write is verified by re-reading the result before the file is handed back.

What to expect from the limits: the port's save format is not documented by Rockstar, so a game update can shift the layout and the editor has to be rebuilt against it. Backups are the whole safety net — a mis-shaped file loads as a new game rather than an error. And no editor of this kind can add content the build does not contain, so mission flags are read and toggled, not invented.

## 💾 Files

- 💾 **Save Locator** — The port save folder is found from the default path, with a manual pick when it has been moved. No registry hunting.
- 🗂️ **Timestamped Backup** — A copy is written before every save action and kept until the result loads in-game. The action aborts if the copy fails.
- ✅ **Re-Read Verify** — The written file is parsed again and the changed fields echoed back, so a bad write is caught before it is played.

## 💰 Values

- 💰 **Cash** — The wallet figure is a plain number, clamped to the field's own width. Applied on the next load, not mid-session.
- 📊 **Stat Records** — Individual stats are editable, from driving and shooting to distance travelled. Values are range-checked against the field type.
- 🎯 **Mission Flags** — Story and side-mission states are listed and toggleable, for a replay of a single chapter without a second save.

## 🚗 Unlocks

- 🚗 **Vehicle Unlocks** — Vehicles are flagged as owned rather than spawned, so they survive a restart and appear where the game expects them.
- 🔫 **Weapon Unlocks** — Weapon entries are marked held, with the attachments the game checks for on load.
- 🏠 **Property State** — Safehouse and garage ownership flags are listed, useful when a save was made early and a route needs the later map.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — the save format is undocumented and build specific
- **Platform:** Windows 10 / 11, x64 against port build 1.0.2.1
- **Category:** Save editor — files, values, unlocks
- **Release status:** Editor build, port-build specific
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the port authors

GTA VI Port Save Editor | GTA VI port save editor | GTA 6 save editor | GTA VI port save file | GTA VI cash editor | GTA VI save tool | GTA VI port mods | GTA 6 save backup
