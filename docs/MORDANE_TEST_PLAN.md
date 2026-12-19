# Mordane: first-pass implementation and validation

Status: **draft implementation, not server-verified**.

## Included

- FLO_Headsman mob definition using WITHER_SKELETON as the conservative fallback.
- Spawn initialization and one-way phase thresholds at 65% and 30%.
- Executioner's Swing with a one-second warning delay.
- First Verdict loop: one marked player, three child anchors, 10-second timeout.
- Anchor death sends ANCHOR_BROKEN to its parent; parent decrements the anchor counter.
- Verdict changes to BROKEN or EXECUTED before follow-up effects.
- Death cleanup removes child entities. No MythicMobs drops are defined.

## Deliberately not included yet

- Gallows Leap. Exact movement and landing behavior needs a controlled test.
- Phase 2/3 Verdict scaling (2 targets / 4 anchors, then team-wide / 5 anchors).
- Stagger implementation. A safe, version-compatible stun method has not been selected.
- Presence/leash reset and shared framework skills.
- EtherealDrops reward configuration. The current repository does not document its boss integration contract.

## Install layout

Copy the YAML files into the matching folders under plugins/MythicMobs/:

- MythicMobs/Mobs/FLO_Headsman.yml -> plugins/MythicMobs/Mobs/FLO_Headsman.yml
- MythicMobs/Mobs/FLO_ChainAnchor.yml -> plugins/MythicMobs/Mobs/FLO_ChainAnchor.yml
- MythicMobs/Skills/FLO_Headsman.yml -> plugins/MythicMobs/Skills/FLO_Headsman.yml

Then run /mm reload and inspect the console before spawning. Do not test this on the live production arena first.

## Required validation sequence

1. Reload parses all three YAML files without errors.
2. /mm m spawn FLO_Headsman creates exactly one boss and initializes phase/verdict variables.
3. Swing warning is visible, and damage only occurs after the warning delay.
4. At 65% and 30% health, phase changes happen once and never move backward.
5. Verdict starts only while state is IDLE; exactly three anchors spawn.
6. Killing one anchor sends one signal to the boss and decrements the counter once.
7. Killing all anchors changes state to BROKEN and prevents timeout execution.
8. If anchors remain after 10 seconds, state changes to EXECUTED and only the marked player receives percentage damage.
9. Killing the boss during Verdict aborts the encounter and removes all children.
10. Repeat tests after /mm reload during Verdict. Delayed skill trees may be interrupted; if observed, add and verify the watchdog before enabling the encounter.

## Known validation blockers

- signal @Parent from a child mob must be tested in the exact installed build.
- The target condition on percentage damage must be confirmed to filter the marked player.
- Particle names and sound identifiers must be checked against the server Minecraft version.
- Health 1800, Damage 12, and Armor 6 are provisional and must be calibrated against actual player damage scale.
- flo_busy protects the swing sequence only. A server reload during its delay can leave the lock set; a watchdog is not implemented yet.

## Rollback

Delete the three YAML files from the MythicMobs folders and run /mm reload. This package does not modify Florentino, BossAccess Skript, EliteMobs, or EtherealDrops.
