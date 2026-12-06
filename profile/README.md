# SC2Arcade.com: StarCraft II Arcade maps, mods and live lobbies

[SC2Arcade.com](https://sc2arcade.com/) is where to find StarCraft II Arcade maps and mods, live lobbies waiting for players, and player profiles and statistics. Developers can build on its API, and this organization hosts Galaxy scripting references and modding tools.

## Play StarCraft II Arcade

- [Browse StarCraft II Arcade maps and mods](https://sc2arcade.com/map)
- [Live lobbies](https://sc2arcade.com/open-lobbies): Arcade games waiting for players across all regions, updated every 10 seconds.
- [SC2Arcade.com Discord server](https://discord.gg/wMzr3RKhpQ): website and API news, Arcade Watcher help, and a home for joint community projects.

## Arcade Watcher: live lobby notifications for Discord

[Arcade Watcher](https://discord.com/discovery/applications/672155669633171488) posts StarCraft II Arcade lobby notifications to your Discord server. Adding it from the Discord App Directory installs Star Watcher, the current bot, developed by Vise as part of StarMods.space. It joins your server as "Arcade Watcher".

- Set up feeds at StarMods.space (sign in with Discord). Feeds from the original Arcade Watcher were not carried over.
- Get help in `#arcade-watcher` on the SC2Arcade.com Discord server.
- Best-effort service with no uptime guarantee.

## Build: API, Galaxy scripting and modding tools

**API**
- [SC2Arcade.com API reference](https://sc2arcade.com/info/api): SC2Arcade.com runs on API v2, which serves lobbies, maps, profiles, clubs, statistics, cosmetics and accounts. The v1 API (`/api/*`) still serves reads until it is retired; retirement will be announced in advance. OpenAPI specs are linked from the page. See the [Terms of Service](https://sc2arcade.com/info/terms-of-service).
- [API v2 design notes and roadmap](https://tmp.talv.space/sc2arcade/api-v2/): why v2 works the way it does and what is planned. A companion to the reference.
- [StarCraft II ladder data API](https://s2-svc-ladder.wan.talv.space/docs/index.html): experimental public API for ranked (melee) ladder data collected from Battle.net, covering seasons, divisions, teams, MMR rankings, Grandmaster boards and 1v1 game summaries. Developed by Talv as a future component of [SC2 Pulse](https://sc2pulse.nephest.com/).

**Galaxy scripting and the StarCraft II Editor**
- [SC2 Galaxy Toolkit](https://github.com/sc2-arcade-watcher/sc2-galaxy-toolkit): Visual Studio Code extension with language support for Galaxy scripting. Work in progress.
- [Talv's Editor Docs](https://mapster.talv.space/): StarCraft II editor docs covering scripting (.galaxy), UI (.SC2Layout), data (.xml) and Star Tools (.M3).
- [SC2 file-format docs](https://github.com/sc2-arcade-watcher/sc2-file-format-docs): partial research notes on StarCraft II file formats, including archives (MPQ/CASC), terrain, UI, IPC, Galaxy and game summaries ([s2gs](https://github.com/sc2-arcade-watcher/sc2-file-format-docs/blob/main/s2gs.md), with a reader script). Coverage is selective.
- [SC2 Galaxy Trigger Recovery](https://github.com/VoVanRusLvSC2/SC2-Galaxy-Trigger-Recovery): rebuilds editable StarCraft II Editor triggers from Galaxy scripts. Partner tool, see Friends & Partners.

## Friends & Partners

Independent StarCraft II community projects by members and friends of this organization. Each is run by, and credited to, its own author.

- [StarMods.space](https://starmods.space/) by Vise ([hometlt](https://github.com/hometlt) on GitHub): StarCraft II Arcade site with live lobbies across EU, US, KR and CN, maps and mods, player profiles and MMR, map and mod ladders, and lobby notifications for Discord and Telegram. Home of the Star Watcher bot. Community: [SC2 ALL RACES Discord](https://discord.gg/hqW2pjgWmb).
  - Star Wiki (Mod Viewer) and Asset Explorer, formerly hosted on sc2arcade.com subdomains, are retired and set to continue at StarMods.space. Asset Explorer: original archive by Vise, expanded together with Talv ([archived source](https://github.com/sc2-arcade-watcher/asset-explorer)).
- [SC2 Galaxy Trigger Recovery](https://github.com/VoVanRusLvSC2/SC2-Galaxy-Trigger-Recovery) by [VoVanRusLvSC2](https://github.com/VoVanRusLvSC2), developed together with Vise of StarMods.space ([contributors](https://github.com/VoVanRusLvSC2/SC2-Galaxy-Trigger-Recovery/blob/main/CONTRIBUTORS.md)): rebuilds editable StarCraft II Editor triggers from Galaxy scripts, for map makers who have lost the editable source of their own maps. Restore a lost Triggers file from your map's `MapScript.galaxy`, turn handwritten Galaxy code into a GUI trigger tree, and recover lobby attributes. Complex maps may keep some sections as Custom Script. Windows x64.
  <br><a href="https://github.com/VoVanRusLvSC2/SC2-Galaxy-Trigger-Recovery"><img src="https://raw.githubusercontent.com/sc2-arcade-watcher/.github/main/profile/assets/trigger-recovery.png" width="560" alt="SC2 Galaxy Trigger Recovery showing recovered Triggers XML next to the original Galaxy source"></a>
- [SC2 Pulse](https://sc2pulse.nephest.com/) by [nephest](https://github.com/nephest): ranked ladder tracker for StarCraft II with a Discord bot and a public API. Uses the SC2Arcade.com API for in-game profile search. Community: [SC2 Pulse Discord](https://discord.gg/GkwVFGNjUH).
- [StarBattle.pro](https://starbattle.pro/) by [Nox](https://github.com/NoxRTS): in-house league tracker for the StarCraft II Arcade map Star Battle Reloaded, with ELO rankings and leaderboards, game and replay history, tournaments, casted games and a replay viewer. Also runs an Arcade ladder (alpha) built from players' profile bank stats.
- [ZCPulse](https://zcpulse.com/) by [dfitzpatrick](https://github.com/dfitzpatrick): stats and ratings site for the StarCraft II Arcade map Zone Control, built from uploaded replays. Covers matches, players, records and map meta, with an ELO ladder, boards, a Hall of Fame and live casts.
- [EpicGUI's Arcade tracker](https://sc2.epicgui.com/) (retired) by [tru](https://discord.com/users/689837870386512005): StarCraft II Arcade tracker with a Windows desktop companion for live lobbies, voice alerts on roster changes, tracked players and a local replay browser. Bringing parts of it to SC2Arcade.com is under discussion.
  <br><a href="https://sc2.epicgui.com/"><img src="https://raw.githubusercontent.com/sc2-arcade-watcher/.github/main/profile/assets/epicgui-sc2.png" width="240" alt="EpicGUI-SC2 desktop companion listing live StarCraft II Arcade lobbies"></a>
- [SCNexus](https://scnexus.net/en) by [MengLuoRJ](https://github.com/MengLuoRJ) (Aiur Covenant): Windows app for managing custom campaigns, map mods and match records, with one-click install and a built-in workshop. Community: [SCNexus Discord](https://discord.gg/U6EbQKdkH2).
  <br><a href="https://scnexus.net/en"><img src="https://raw.githubusercontent.com/sc2-arcade-watcher/.github/main/profile/assets/scnexus.png" width="420" alt="SCNexus campaign manager showing the official StarCraft II campaigns"></a>

## Other community projects

- [DreamProtocol](https://awa.run/app): cloud saves and a desktop app for the UAC Arcade map (Chinese-language site). An independent project, run separately from SC2Arcade.com.

<sub>SC2Arcade.com is registered to, hosted and maintained by Talv, in his spare time and at his own cost. Built with past help from Remilia ([TeraForce](https://github.com/TeraForce)), whose earlier research the current stack builds on. Projects listed on this page are independent, and being listed implies no commitment to SC2Arcade.com. Not affiliated with Blizzard Entertainment.</sub>
