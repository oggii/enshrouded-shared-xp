# Changelog

## 1.1.9 (2026-12-10)

- Works on server build 27235125 (the game hotfix of 9 December 2026, game version 1.0.2.4)
  as well as 27094742, 27054986, 26430253, 26083076 and 25988414. Nothing the mod reads moved
  in this build; it only did not know it yet and stayed off to be safe.
- Checked: every hook site and the code around it compared with build 27094742, selftest on
  all six builds, start on a server with the new build. Not checked yet: sharing in game on
  the new build.

## 1.1.8 (2026-12-03)

- Works on server build 27094742 (the game hotfix of 3 December 2026) as well as 27054986,
  26430253, 26083076 and 25988414. Nothing the mod reads moved in this build; it only did not
  know it yet and stayed off to be safe.
- Checked: every hook site and the code around it compared with build 27054986, selftest on
  all five builds.

## 1.1.7 (2026-12-02)

- Works on server build 27054986 (the game update of 1 December 2026) as well as 26430253,
  26083076 and 25988414.
- That update moved the place where the mining code keeps the id of the player who dug. With
  the old fixed position, mining XP would have gone to the wrong entity or to nobody. The mod
  now reads that position from the game's own code at start, like the entity table since
  1.1.5 (which moved again in this build and was found without a change).
- The selftest checks the new position on all four builds.
- Checked: every hook site and the code around it compared with build 26430253, selftest on
  all four builds, start on a Windows server with build 27054986. In game on 2 December the
  mining XP was credited to the right player (seen on my own server with my private build,
  which uses the same hook and the same offset). Not checked yet: sharing with two players
  in game on the new build.

## 1.1.6 (2026-11-25)

- `ShareQuestXp` (default 1, so nothing changes): `0` shares no quest XP at all. For servers
  that also run Quest Catch-Up, which gives every player the quests they missed; with quest
  sharing on, the other players online would get that catch-up XP a second time.

## 1.1.5 (2026-11-25)

- Fix for server build 26430253: 1.1.4 started and said "active", but shared nothing on that
  build. The game moved the table it uses to tell which player the experience system is
  visiting; the mod now reads that position from the game's own code at start instead of
  having it fixed, on every build.
- The selftest checks that position too.

## 1.1.4 (2026-11-25)

- Works on server build 26430253 (the early November update) as well as 26083076 and
  25988414. All hook sites have the same code as before; only their addresses moved.
- The selftest knows the hook sites of all three builds.

## 1.1.3 (2026-10-22)

- Works together with other mods that add a chat line at the same spot (the Enshrouded Live
  Map): whichever mod starts second adds its hook on top of the first one, so both lines come.
  Before, Shared XP could miss the join line when the other mod hooked it first; XP sharing was
  never affected.

## 1.1.2 (2026-10-22)

- Chat line on join: right after the server's "Player X joined." line, the chat shows
  "Shared XP 1.1.2 is active: non-combat XP is shared with everyone online." (or "all XP"
  with `ShareCombatXp=1`). Asked for on Nexus by a player whose host updates the server
  automatically.
- After a game update this version does not support, the mod still shares nothing, but the
  chat now says so: "Shared XP 1.1.2 is NOT active: the server was updated and this version
  does not support it yet. XP is not shared. Look for an update on Nexus Mods."
- `AnnounceInChat` (default 1): set 0 to turn the line off. The line goes to everyone online,
  once per player who joins, and needs text chat enabled on the server.
- If the server's join line cannot be found (on a much changed build), there is simply no line;
  XP sharing is not affected.
- `TestUnknownBuild=1` (test only) makes the mod behave as on an unsupported build.
- The selftest checks the join line in both server builds and reports whether the chat warning
  would work on a build the mod does not support.

## 1.1.1 (2026-10-21)

- Works on server build 26083076 (the 20 October update) as well as 25988414. Three hook
  patterns contained call addresses that moved with the update; they now use wildcards, and
  the add helper is taken from the call the two XP systems make. The log names the build.
- The selftest knows the hook sites of both builds.

## 1.1.0 (2026-10-19)

- `ShareCombatXp` (default 0): combat XP is shared too. Players far from a kill get the XP the
  players at the kill got (the largest amount, once per kill); players at the kill get nothing
  extra. Asked for on Nexus, so a player who mines does not fall behind a friend who fights.
- The selftest also checks the combat hook site.

## 1.0.0 (2026-10-19)

First public release, for Enshrouded 1.0 server build 25988414.

- Shares exploration, lore, quest, mining and item-set XP with every online player, at any
  distance. Combat XP is left to the game.
- `Multiplier` for the shared amount, logging switches, solo test mode.
- `DoubleQuestXp`: quests finished together give the quest XP once (default) or also the
  other players' share.
- Inactive on any other server build; the server then runs unmodded.
- `xpshare_selftest.exe` checks a server exe on disk.
