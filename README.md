# Better Spawn Sync

A (vibecoded) quality-of-life mod for Geometry Dash designed to make music sync more consistent across attempts.

In vanilla, the song starts playing at the next available FMOD chunk after you respawn. Since the chunk cycle operates independently from the respawn clock, this alone can make the song offset vary by nearly 12ms from attempt to attempt. This mod forces the song to start playing at a constant time (34ms) after you respawn, using that 34ms as a lookahead period so that the song can start playing mid-chunk if needed. It also skips the song ahead to match, so you don't need to offset anything manually.

the following is written by opus 5.6 vvv

## This version

A personal build, based on [better-spawn-sync](https://github.com/psycho-visual/better-spawn-sync) by psycho-visual and its open pull requests #1 (song triggers) and #2 (pausing) by navinor. The original has no license, so ask psycho-visual before sharing builds of it.

Added on top:
- OGG songs work after pausing and with song triggers (a jump in an OGG takes about 100 ms, more than the pull requests allowed)
- exact song position at start positions
- a switch for each part in the mod's settings
- less work per frame

It has the same mod ID as the original and replaces it. Remove Song Hold if you have it: this does its job.
Tested in a simulated game with the real FMOD library (2.00.22 for Linux), not yet in Geometry Dash.

To build: push to GitHub, open the finished run under Actions, download the file for your game version, unzip it and put the .geode file in `geode\mods`.

## Good to know

- It only changes song timing (on respawn, song triggers, and unpause). Physics and inputs stay the same.
- **Song triggers:** both `Prep` + `Load Prep` and non-prepped song triggers are scheduled on FMOD's DSP clock. If a non-prepped trigger's song takes longer to open, the mod skips further into the track to stay on beat (if loading stalls past 2 s, the trigger falls back to vanilla start).
- **Pausing mid-attempt:** unpausing re-seeks and schedules active music channels on FMOD's DSP clock using the same ~34 ms lookahead as respawning.
- The sync takes about 25 seconds to settle after you open the game.
- It doesn't remove delay from Bluetooth headphones or speakers.
- If you play for a list or leaderboard, check its rules on mods first.
- Live timing measurements exist only for GD 2.2081 single-song respawns; GD 2.2091, song triggers, and pause/resume timing have not been measured in-game yet.

## Build

You need the [Geode SDK](https://docs.geode-sdk.org) with `GEODE_SDK` set, CMake, Ninja and Clang.

```
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build
```

That builds the GD 2.2081 version with Geode 5.11.2. For GD 2.2091, run the same commands in the `gd-2.2091` folder with Geode 6.1.0.

`-DSONGSYNC_COMPARE=ON` makes a test version that syncs every other attempt and logs the timing of each one.
