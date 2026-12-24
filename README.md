# Mob Control "Kraken Island": V3 deliverables

A third playable ad for Mob Control, built in Unity with Luna (Unity Playworks) from the game's own assets.
It uses the same controller and mechanics as V1 "Bridge Rush" and V2 "Canyon Clash" (hold to fire a crowd from
a cannon, gates multiply it, champions, twin-cannon crate), on a new level made after the reference video:
one boss fight against **Krill McKraken**, a giant pink squid at the end of an island path. This folder holds V3,
in the 4 store redirections, for all 9 networks.

## Summary

- **One round, all boss.** The squid sits in the sea at the tip of a sandy island path and spits pink mobs from
  his mouth. The player's crowd wears his HP down.
- **He can't be beaten in the ad.** He has 40,000 HP, and it stops at 1,000. Getting him there completes the level:
  the waves stop and the store opens ("FINISH HIM IN THE FULL GAME!").
- **Hard but fair.** In automated playtests a good player lasts about 25 to 35 s and a player who stops touching
  loses in about 7 s.
- **Same build and export flow as V1 and V2:** Luna concept `MobControl_V3_KrakenIsland`, 4 creatives, 36 network
  files, a 30 s gameplay video, the concept card and the portal form.

## What's in this folder

| Folder | Contents |
|---|---|
| `1_Concept/` | `CONCEPT_CARD_V3.png` / `.pdf` (one-page concept card) and `PORTAL_FORM.md` (the text for each field of the portal's concept form). |
| `2_Portal_assets/` | `MobControl_V3_KrakenIsland_gameplay.mp4`: 30 s gameplay recording (1080x1920, 30 fps, with sound). `screenshots/`: seven 1080x1920 stills of the flow. |
| `3_Exports/V3/` | The playable files: 4 redirections x 9 networks = 36 files, one folder per network (below). |
| `4_Source/` | The full Unity project, unzipped (V1, V2 and V3 share it). Build steps and every parameter are in `PARAMETERS.md` and `CROWD_README.md` in the project root (V3 sections at the end). |

## Mechanics

| What | How it works |
|---|---|
| Fire | Hold anywhere to fire blue mobs from the cannon. Drag left and right to aim. |
| Gates | Left lane: **x3** by the cannon, then **x2**. Right lane: **x2**, then the **100 crate**. A sliding **x2** sits in front of the squid. A row of wooden stakes splits the path into the two lanes. |
| 100 crate | 100 hits break it and give the **twin cannon** (two mobs per shot). |
| Champion | Every few seconds of firing fills the meter; let go to launch a Champion, who smashes through the pink mobs and hits the squid for 625. |
| Damage | Each blue mob that reaches the squid takes 25 HP off. His bar at the top of the screen ("Krill McKraken LVL 1") shows the HP (40.00K at the start), with a yellow trail behind each hit. |
| The squid | Spits pink mobs from his mouth from 1.5 s, a little faster every second (up to 2.8 a second), plus a squad of 5 every 4.8 s that grows by 2 each time. Gates also multiply his mobs, so they must be met head-on. |
| Win (complete) | The squid's HP can't drop below 1,000. Reaching it completes the level: his waves stop and the store opens with the end card. He stays alive. |
| Fail | 8 pink mobs reaching the cannon lose the round: play stops and the "SO CLOSE! PLAY THE FULL GAME" popup shows with DOWNLOAD. The store opens only on the tap. |

## Exports

One folder per network, each with the same 4 redirections. The network is in every file name.

| Folder | Files | Format | Store call |
|---|---|---|---|
| `UnityAds/` | `V3_R*_unityads.html` | single HTML, MRAID 3.0 (Luna's own export) | `mraid.open()` |
| `AppLovin/` | `V3_R*_applovin.html` | single HTML, MRAID 2.0 | `mraid.open()` |
| `ironSource/` | `V3_R*_ironsource.html` | single HTML, MRAID 2.0 (with the `mraid.js` tag) | `mraid.open()` |
| `Moloco/` | `V3_R*_moloco.html` | single HTML, MRAID 2.0 | `mraid.open()` |
| `Snapchat/` | `V3_R*_snapchat.html` | single HTML, MRAID 2.0 | `mraid.open()` |
| `Meta/` | `V3_R*_meta.html` | single HTML, no MRAID, under 2 MB | `FbPlayableAd.onCTAClick()` |
| `Google/` | `V3_R*_google.zip` | zip with `index.html`, `ad.orientation` tag and Google's `exitapi.js` | `ExitApi.exit()` |
| `TikTok/` | `V3_R*_tiktok.zip` | zip with `index.html` + `config.json` (orientation), TikTok Playable SDK | `window.openAppStore()` |
| `Mintegral/` | `V3_R*_mintegral.zip` | zip; zip, folder and HTML share one name | `window.install()`, plus `gameReady()` / `gameEnd()` |

Google, TikTok and Mintegral only accept zip uploads; each zip holds the same single self-contained HTML.
Every file is 1.3 to 1.5 MB (all networks allow 5 MB; Meta's 2 MB cap is met).

### The 4 redirections

| File | Redirection | What happens |
|---|---|---|
| `V3_R0_CTA_only_*` | CTA only | The first tap anywhere opens the store and shows the end card. Nothing is played. |
| `V3_R1_end_of_round_1_*` | End of the first level | The fight is played. When the squid is nearly dead (1,000 HP) the level is complete: the store opens with the end card. |
| `V3_R2_win_or_fail_*` | On win or fail | The fight is played. Nearly killing the squid opens the store; a loss shows the fail popup. |
| `V3_R3_after_40s_*` | Long play, 40 s+ | The fight is played. The store opens at 40 s ("YOU'RE UNSTOPPABLE!"), or earlier if the squid is nearly dead. |

**A lost round** (redirections 1 to 3) stops play and shows the fail popup, "SO CLOSE! PLAY THE FULL GAME",
with the DOWNLOAD button. The store opens only when the player taps it.

Every end card has the same DOWNLOAD button, and a DOWNLOAD button sits top left during play.
Store links: App Store `id1562817072`, Google Play `com.vincentb.MobControl`.

## How it was made and checked

- Luna: app **Mob Control**, concept **MobControl_V3_KrakenIsland**, 4 creatives `V3_R0_CTA_only`,
  `V3_R1_end_of_round_1`, `V3_R2_win_or_fail`, `V3_R3_after_40s` (all in Draft).
- Luna's download gave the `V3_R3_after_40s` Unity Ads file. The other three Unity Ads files were made from it by
  changing only the two values Luna changes between creatives: the creative ID (`window.LUCID`) and
  `storeRedirect` (0, 1, 2). This matches Luna's own V2 files, which differ in exactly those two values.
- Luna's free plan exports Unity Ads only. The other 8 networks are made from the Unity Ads files by
  `Tools/make_network_exports.py`: the game is the same, and only the network code at the end of the page is
  swapped for each network's own (table above).
- **Self-test, all 36 files:** each file was opened in a browser with that network's API stubbed. The game starts
  with no errors; in "CTA only" the first tap calls the network's store function; in the other 3, a lost round
  shows the fail popup without opening the store, and DOWNLOAD then calls the network's store function.
  **All 36 passed** (and, for Mintegral, `gameReady` and `gameEnd` are called).
- In the Unity project, **Crowd Cannon > Rebuild V3 Scene (Kraken Island)** builds the level, and
  **Crowd Cannon > V3 Screenshots** plays it with a scripted player: a good player lasts about 35 s, an idle player
  loses in about 7 s, and knocking the squid to his HP floor opens the store with him still alive.

## Brief checklist

| Brief | Status |
|---|---|
| Source code: full project, build steps, README of its parameters | `4_Source`; `PARAMETERS.md` and `CROWD_README.md` |
| Exports: 4 redirections for AppLovin, Unity Ads, ironSource, Google, Meta, TikTok, Snapchat, Moloco, Mintegral | `3_Exports/V3`, 36 files |
| One self-contained file per network, under 5 MB | Yes, 1.3 to 1.5 MB |
| Sound only after the first tap | Yes |
| 20 to 30 s screen recording | `2_Portal_assets/MobControl_V3_KrakenIsland_gameplay.mp4` (30 s) |

## Before going live

- **Not yet checked in the networks' own tools.** Recommended: AppLovin playable preview,
  the Google Ads HTML5 Validator, and Mintegral's playable test tool.
- In redirections 1, 2 and 3 the store opens by itself at the redirection moment, as in V1 and V2.
  Mintegral and Unity Ads ask for store redirects to follow a tap, so their review may reject those three;
  if so, the game can show the end card there and open the store on the tap instead (one setting in code).
- The squid is built from simple shapes (the project has no squid model), so he is close to the video's squid
  rather than identical. A real squid model can replace the "Body" object without changing the game.

## About this clean copy

- The source zip in `4_Source` holds only what the V3 level uses. Other versions' files and unused original art were removed.
- Open `Assets/CrowdCannon/Scenes/CrowdCannonV3.unity` to play or build.
- The **Crowd Cannon** editor menu (rebuild scene, self-test, recorder) and its original art are not included, so ignore steps in `PARAMETERS.md` and `CROWD_README.md` that use them. They are in the original full source zip.
- **Opens without Luna.** A small stand-in (`Assets/CrowdCannon/Editor/LunaStandIn`) replaces the plugin so the level plays in the Editor. To build the ad, install Luna 6.1.1 and add this line under `dependencies` in `Packages/manifest.json`, with your own path: `"uk.lunalabs.luna": "file:C:/LUNA/6.1.1/scripts",`. The stand-in then switches itself off.
