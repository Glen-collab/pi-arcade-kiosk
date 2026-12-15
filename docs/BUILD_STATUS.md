# Cocktail table — build status

Written 2026-09-23. Everything below is done and verified unless it says
otherwise. Read `mspacman_cabinet_build.md` for the design and the reasoning;
this file is the "where did we get to" snapshot.

**One-line summary: the software is finished and tested. What's left is
physical — a monitor power brick, control panels, and the cabinet.**

---

## The Pi

| | |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.5, 4 GB |
| Hostname | `pi-cocktail` (deliberately not `pi-arcade`, which the Zero 2 W holds) |
| IP | `192.168.1.177` on the house WiFi |
| OS | Raspberry Pi OS **Desktop** 64-bit, Debian 13 Trixie, labwc/Wayland |
| Boot | 256 GB NVMe in a Realtek RTL9210CN **USB** enclosure — the Pi 4 has no PCIe, so the M.2 HAT bought for a Pi 5 does not apply |
| Disk | 217 GB free |
| SSH | key auth working from this Windows box (`~/.ssh/id_ed25519`, "claude-on-bsa-tv-3") |
| sudo | passwordless via `/etc/sudoers.d/010_pi-nopasswd` |

**Connect with `ssh -4 pi@pi-cocktail.local`.** The `-4` matters: mDNS hands
back an IPv6 link-local address that times out mid-handshake over WiFi. Or use
the IP directly.

**Boots straight into the arcade.** `pi-arcade.service` is enabled, and
`install/labwc-autostart` (copied to `~/.config/labwc/autostart`) waits for the
picker to answer, then respawns Chromium forever so a crash never leaves the
cabinet on a desktop. Verified by an actual reboot: the Pi came up, started the
picker, went idle, and fired a correctly-split attract demo with nobody
touching it. Screen blanking is off.

A user autostart REPLACES `/etc/xdg/labwc/autostart` rather than adding to it,
which drops the desktop wallpaper, the taskbar and the XDG autostart apps. That
is wanted here — no furniture behind the picker, nothing for a player to tap
into. Audio is unaffected because pipewire runs from systemd user units.

**Not done:** Tailscale. `sudo tailscale up` needs a browser to authorise, so
it was left for Glen. Until then the Pi is LAN-only.

### Installed

RetroArch 1.20.0, cores `nestopia` / `snes9x` / `mgba` / `parallel_n64` (the
last pulled from the libretro buildbot by `install/install.sh`), Flask, and 439
joypad autoconfig profiles. `pi-arcade.service` is enabled and running; see
the autostart note above.

---

## Library

**1,268 games: 847 NES, 421 SNES.** Every one boots.

- NES came from `F:\3538 NES ROMS...\Roms\USA` (857 files)
- SNES came from `Desktop\snes`, which is byte-identical to `F:\SNES`
- **GBA and N64 deliberately skipped.** GBA is a single-player handheld library
  with a 3:2 aspect the shader would need reworking for. N64 will not render
  acceptably on a Pi 4 — `parallel_n64` needs desktop OpenGL the Pi does not
  have, and its marquee multiplayer is native split-screen anyway.

### Three cleanups already applied

1. **35 SNES entries were directories**, each wrapping a loose `.smc`, so the
   picker could not see them. They happened to be the headline titles — Turtles
   in Time, Street Fighter II, Contra III, Super Castlevania IV, Ultimate MK3.
   Flattened with checksum dedup. This was pre-existing on the Desktop, not
   caused by the transfer.
2. **16 bad ROMs removed** after the sweep below. Originals remain on F:.
3. **24 duplicate `.smc` files removed** where the same game also existed as a
   `.zip` — fallout from cleanup 1.

### ROM sweep

Every ROM was booted for 60 frames to see whether the core accepted it. Full
results in `rom_sweep_results.tsv`. **1,292 of 1,308 passed (98.8%).**

The 16 failures, now deleted from the Pi:

| System | Titles |
|---|---|
| NES | Adventures of Captain Comic, Al Unser Jr Turbo Racing `[a1]`, CIRCUS.NES, Crystalis (Prototype), Deja Vu, Lode Runner, M.U.S.C.L.E., Secret Scout, Ultimate Stuntman, Xenophobe |
| SNES | Bram Stoker's Dracula, Dragon-Ball Z Super Butouden (ENG), Stargate, Stone Protectors, Tuff E Nuff, Twisted Tales of Spike McFang |

Retail `Crystalis` and `Al Unser Jr` survived — only a prototype and an
alternate dump failed.

Most of these are **HANG**, not "won't load": the core wedges hard enough to
ignore SIGTERM. In a sealed cabinet that is a locked-up table with no way out
but the power lead, which is why the sweep was worth running before any wood
was cut. `timeout` alone could not kill them; `timeout -k` was required.

**Worth knowing:** `Stargate (U) [!]` and `Tuff E Nuff (U) [!]` carry the `[!]`
verified-good-dump tag. They are not corrupt — they hang `snes9x` specifically.
A different core (snes9x2010, bsnes, mesen-s) would likely run them, via a
per-game core override in `launch_game.sh`. Nobody has tried.

**All Street Fighter and Mortal Kombat titles passed** and are live: SF II,
SF II Turbo, Super SF II, SF Alpha 2, SF 2010 (NES), MK, MK I, MK II, MK III,
Ultimate MK3.

---

## The shader — verified working

`shaders/cocktail-2p.glslp` + `.glsl`. Installed at
`~/.config/retroarch/shaders/` on the Pi.

Splits the viewport left/right, draws the same frame into each half rotated 90
degrees in opposite directions. **Players sit at the two ENDS of the monitor**,
facing each other along its long axis — not the top and bottom edges. Each gets
1080x810.

### How it was verified without a monitor

RetroArch's `--max-frames-ss` takes a screenshot at the end of a headless run,
so frames can be captured off the Pi with nothing plugged in. Compare each
candidate transform of each half against a no-shader capture of the same frame
by normalised cross-correlation.

**Both seats score 0.9976** against the known-good reference; the mirrored
alternative scores 0.3692. Not "looks right" — measured.

### Two bugs found this way, and a lesson

1. **The halves were swapped.** Each player was reading the half rendered for
   the person opposite — a clean rotation, but 180 degrees out for the viewer.
   Fixed by exchanging the branches.
2. **A "fix" that made it worse.** The first capture was misread as mirrored,
   and a y-flip added to correct it. The mapping was already a clean rotation
   and the flip *introduced* a mirror. Reverted.

**A rotation can never produce a mirror.** Mirrored output always means an odd
number of flips crept in, so the fix is to remove one, never to add one.

And: judging rotated text by eye is unreliable. Raw MSE could not separate the
candidates either. Correlation against a known-good capture could.

### Wiring

Cocktail mode is a **per-launch** option, not a global setting — a 6th
positional arg on `launch_game.sh`, set by the picker when the URL carries
`?table=1`. Global `video_shader_enable` would put the split on every game
forever, including single-screen play. A missing preset falls back to shaders
off rather than launching into a broken pipeline.

**The cocktail branch must emit BOTH `video_shader_enable = "true"` and the
`--set-shader` argument.** `--set-shader` supplies the path but still obeys the
switch, so with the switch false in `retroarch.cfg` the preset is accepted and
then ignored — the game runs unsplit with no warning anywhere. This cost an
hour, and the earlier "verified working" split had in fact been running on a
stale global `true` left over from testing.

Both call sites in the picker must pass the flag. `frontend/app.js` launches
from the tile handler AND from the idle attract loop, and the attract path was
missed at first — so the screensaver, the thing an idle cabinet shows all day,
ran unsplit.

`video_force_aspect = false` is required, or RetroArch letterboxes the panel
before the shader sees it.

**GLSL, not `.slang`** — the Pi's V3D stack gives RetroArch only OpenGL ES 3.1,
and it reports `Default shader backend found: glsl`. A `.slang` shader has no
backend to load into and fails silently.

---

## Performance — not a concern

Measured with the shader active, headless, unthrottled:

| Title | FPS | vs 60 |
|---|---|---|
| Turtles in Time | 404 | 6.7x |
| Street Fighter II | 397 | 6.6x |
| Contra III | 394 | 6.6x |
| Yoshi's Island (SuperFX2) | 332 | 5.5x |
| Doom (SuperFX2) | 272 | 4.5x |
| Kirby's Dream Land 3 (SA-1) | 270 | 4.5x |
| Kirby Super Star (SA-1) | 223 | 3.7x |
| Super Mario RPG (SA-1) | 222 | 3.7x |

The SuperFX and SA-1 titles expected to be too slow are the slowest here and
still run at nearly 4x what they need. That worry was unfounded.

**Caveat:** headless, so this proves **CPU-side emulation** has 3.7-6.6x
headroom. The GPU and presentation path is not measured. An A/B of the shader
came back showing negative cost, which is impossible — run-to-run variance
(~15%) swamps it, so shader cost is below the noise floor rather than known.

---

## DEPLOYED TO THE PI 2026-12-15 (was: waiting to deploy, written 2026-12-14)

**Done 2026-12-15:** every file below copied, md5-checked against this PC, and served by
the kiosk (Flask on :8088, games under /table/). Backup of the replaced files on the Pi:
`~/deploy-backup-2026-12-15/` (127 MB). Nothing on the Pi had been hand-edited (every
file matched a git version first). Still to check by eye on the cabinet: steps 4 and 5.

The Pi was off while this was built, so none of it was on the cabinet until then.
Everything is pushed to GitHub; the Pi's copies are NOT git checkouts, so the
update is a file copy. Do this the next time the Pi is on the LAN.

**What is waiting**

| Repo | Commit(s) | Files |
|---|---|---|
| `table-arcade` (main) | `cef0897`, `2e63e80`, `75ccd3b` Ribbit + Big Pond; `7ca930c` six-button | `index.html`, `README.md`, `games/ribbit.html`, `games/assets/ribbit/champion-red.png`, `games/assets/ribbit/champion-blue.png`, `games/word-forge.html`, `games/rainbow-unicorn-quest.html`, `games/pinball/js/input.js` |
| `pi-arcade-kiosk` (cocktail-table) | `4ee256a` Ribbit map; `2fd59d3` six-button, plus this edit | `frontend/table-shim.js`, `docs/CONTROLLERS.md`, this file |

| `star-trek` (master, separate repo) | `af7a902` US spelling, `fde263e` break-away, `26a3ce6` comm faces, `cf3f881` enemy hails, `41a167e` music + sounds | run `./deploy.sh` in `Desktop/star-trek`: it copies `games/star-trek.html` AND `games/assets/startrek/` (now with the six enemy ships from Glen's Meta sheet plus three *-away.png break-away side views and 16 portrait-*.png faces: 8 crew + 8 villains, 2026-12-14; plus Glen's music, sound effects and voice clips in sfx/ and voice/, originals in source/2026-12-14/) to the Pi with an md5 check. The ship PNGs are on THIS PC only, never in git: a fresh clone does not have them. |

| **Star Trek: backdrops, star chart, new officers** | `star-trek` `ce19f36` | same `./deploy.sh` run; it also copies the new art (bg-*.jpg and portrait-riker/troi/crusher/guinan, plus replaced picard/worf/data PNGs), which exists only on the PC. Check: battles have painted space behind them and faces show beside console questions. |
| **Star Trek: YOU + CPU, 1-player console** | `star-trek` `58654db` | same `./deploy.sh` run. Check: setup shows YOU + CPU; in it the CPU flies the top screen and shoots ships. |
| **Star Trek: voice clips + engineering board** | `star-trek` `7e78b92`, `ec26b02` (voices, beeps), `3b89c11` (board), plus `a930753` (blasts, supply pods) and `6c3b4e0` (pod art, head-on Bird-of-Prey, explosions) | same `./deploy.sh` run (the clips are local-only, in voice/ and sfx/). Check: the engineering console shows four cards (SHIELDS, CREW, HULL, WEAPONS) and a direction opens one; phasers pop enemy blasts; B on a supply pod tractors it in; kills show the Falcon Gunners explosion art (explosions-*.png and pod-*.png are local-only, in assets/startrek/). The game now also loads `games/academy/` (deploy.sh copies it). |
| **Starfleet Academy** (new game) | `star-trek` `6691da7`, `table-arcade` `0214598` (menu tile), `pi-arcade-kiosk` `d7a223a` (controls) | the same `./deploy.sh` run copies `games/starfleet-academy.html` and `games/academy/` (question files); also copy `table-arcade/index.html` and `pi_arcade_kiosk/frontend/table-shim.js` as listed above. Check: the STARFLEET ACADEMY tile is on the menu and an exam starts with 2 cadets. |

What it adds on the cabinet: **Ribbit** (new game, 10 levels to the Big Pond)
and **six-button SNES-style controls** in every table game, with a
CONTROLS ▸ entry in the pause menu (see `docs/CONTROLLERS.md`).

**How (from the Windows box, Pi at `pi@192.168.1.177`, always `ssh -4`)**

1. `ssh -4 pi@192.168.1.177 'cd ~/table-arcade && md5sum index.html games/*.html games/pinball/js/input.js; md5sum ~/pi_arcade_kiosk/frontend/table-shim.js'`
   and compare with the same files at the commit last deployed. Anything that
   differs from BOTH that commit and the new one was edited on the Pi: stop
   and look before overwriting it.
2. Back up what will be replaced:
   `ssh -4 pi@192.168.1.177 'mkdir -p ~/deploy-backup-$(date +%F) && cp -r ~/table-arcade/index.html ~/table-arcade/games ~/pi_arcade_kiosk/frontend/table-shim.js ~/deploy-backup-$(date +%F)/'`
3. Copy the files in the table above (`scp`), into `~/table-arcade/...` and
   `~/pi_arcade_kiosk/frontend/`. Make `~/table-arcade/games/assets/ribbit/`
   first.
4. No restart: the kiosk serves from disk. Reload the picker (or reboot) and
   check, on the screen: Ribbit's tile is in the picker; Star Trek's enemies are pictures, not line drawings; Ribbit starts in
   2 PLAYER; Start opens the pause menu and shows CONTROLS ▸.
5. With the real arcade sticks: if any button does the wrong thing, pause >
   CONTROLS ▸ > TEACH MY CONTROLLER for that seat, once. It is remembered on
   the Pi's browser for every table game.
6. Strike this section out (or delete it) once done.

---

## Still to do

**Physical, blocking everything visual:**

1. **12 V 3.33 A power brick** for the Dell S2440L. Search "Dell S2440L power
   adapter"; the S2240L/S2340L share it. A 12 V **5 A** unit costs the same and
   leaves headroom to run cabinet lighting off one supply.
2. Control panels — undecided. Rebuilt arcade panels, embedded pads, stored
   controllers, or an external stick. A USB encoder per side makes any of them
   look like a normal gamepad to the kiosk, so the launch path does not change.
3. Cabinet. Cutting the Ms. Pac-Man or building new are both acceptable.
   Measurements list is in `mspacman_cabinet_build.md`.

**Software, all optional:**

- Tailscale (needs a browser)
- Per-game core overrides, which would likely recover Stargate and Tuff E Nuff
- Arcade core (MAME/FBNeo) — needed for 4-player Turtles and Gauntlet II, which
  are arcade ROMs, not console ports
- ~~Controller input untested~~ — **done.** Two DragonRise pads (`0079:0126`,
  identical VID/PID) enumerate as js0/js1, both send input, the matching
  `iNNEXT SNES Gamepad` autoconfig profile is found, and the launcher reports
  `input_max_users = "2"`. Two-player Contra played.
- ~~Audio unverified~~ — **done.** Re-enabled after benchmarking had left
  `audio_enable = "false"` persisted in retroarch.cfg, and pointed at
  `plughw:0,0` (the HDMI sink). Note the S2440L has NO speakers; its AUDIO OUT
  is a line-out needing powered speakers.

---

## What is and is not in git

**In git**, on branch `cocktail-table` of `Glen-collab/pi-arcade-kiosk`: the
shader, the launcher, the backend and frontend changes, `tabletop.json`, all
docs including this file, and the sweep results TSV.

**Not in git, and would be lost if the Pi were reimaged:** the ROMs (they live
on F:), the Pi's `retroarch.cfg`, the SSH key in `authorized_keys`, and the
sudoers file. All reproducible from `install/install.sh` plus this document.
