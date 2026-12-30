# Halo

See where game sounds come from. Halo listens to what your PC is playing and draws a sound radar over your game:
a ring at the bottom of the screen with an arc pointing at each footstep, shot or explosion, and a glow on the
screen edge on the side the sound came from.

Made for players with microtia, aural atresia or any one-sided hearing loss, and for anyone who plays without
hearing everything. With hearing in one ear, sounds on the other side can be quiet or missing and it's hard to tell
where anything comes from. Halo reads the direction from the game's own audio, so it works however you hear it.

Adjust the wave ring and edge glow, follow simultaneous sounds by pitch and save a game sound for practice.

## Features

- **Sound waves** around a ring: 72 bars rise and fall with the volume from each direction, colored by pitch
  (deep to high). Or calm arcs. Out of the box Halo shows where and how loud, never what a sound is.
- **Wave strip**: left and right volume scrolling under the ring, like a DJ deck.
- **Ring themes**: Sound waves, Sonar, Bold, Minimal, Ribbon (a straight bar like a shooter compass) and Arcs, with an
  optional dark backing for bright games, plus thickness and bar height.
- **Put it anywhere**: seven preset spots, left/right and up/down nudges, drag it in the app's preview, or "Place on
  screen" to drag it over your real game.
- **Studio manager**: a live stage with every overlay part as a layer you can show, hide, select and drag, and an
  inspector for the selected part. An **in-game quick panel** (Ctrl+Alt+O) changes the look mid-match.
- **Learns while you play**: press Ctrl+Alt+M after your own sound ("That's me") or Ctrl+Alt+H to hide sounds like
  the last one. Your footsteps are also learned by their rhythm.
- **Game profiles** that switch by themselves, and **only while a game is in front** mode.
- **Hearing check**: two minutes with headphones suggests your hearing profile.
- **Direction on normal headphones** from which ear hears a sound first, plus **distance** (far sounds fainter).
- **Weak-side mark by ear** in one-ear mixes, and **DualSense** rumble.
- **Ignored apps**: Spotify, Discord voice, videos in the browser and anything else you pick never show on the radar.
  You still hear them.
- **Your own sounds** (played the same in both ears) glow as a faint inner ring instead of pointing anywhere.
  "Learn my sounds" listens while you walk around so only sounds like yours are treated as yours.
- **Edge glow** on the left or right edge (and optionally top and bottom for ahead and behind).
- **Hearing profile**: hearing level per ear (normal to none) and which pitches are hardest. Sounds on the harder
  side, at those pitches, are drawn bigger and stay longer, by an amount you choose. Or show only that side.
- **Surround helper**: the game plays into a 7.1 device, Halo reads all 8 channels for a full 360° radar and plays
  a stereo, mono, left-ear-only or right-ear-only mix on your headphones.
- **Accessibility**: color-blind-safe and high-contrast palettes, direction in words ("Behind left"), adjustable
  text size, no-flash mode, less motion.
- **Controller rumble** toward the sound (Xbox-style controllers and DualSense). Settings, Controller lists your
  controllers with a buzz test for each side and a live test of every button and stick.
- **Several sounds at once** on surround devices, each pointing its own way.
- **Check directions**: plays soft clicks on each speaker and shows where Halo heard them.
- **Sound names (optional, off by default)**: names footsteps, gunshots, explosions, doors, voices, vehicles and glass
  next to the ring. Turning it on shows a warning first: **some games and tournaments count this as cheating**, so
  check each game's rules and keep it off in that game's profile where it isn't allowed. Uses Google's YAMNet sound
  model (Apache 2.0, 16 MB, downloaded once when you turn it on, checked by SHA-256), run on your PC by tract.
- **Practice range**: Halo plays footsteps, gunshots (near and far), doors, explosions, glass, hits and reloads from
  a random direction and distance; you point to where you heard it and see where it really was. Practice with
  Halo's radar showing (it's drawn inside the answer ring, and you see where Halo pointed) or with your ears only.
  Track your accuracy in left or right rounds and your average error in degrees on the direction ring.
  Save sounds from your own games with Ctrl+Alt+R. The built-in sounds are public-domain (CC0) recordings.
- **Recent sounds**: the last few sounds with their direction, for when one went by too fast.
- Shortcuts: `Ctrl+Alt+P` shows or hides the radar, `Ctrl+Alt+T` shows test sounds. Every shortcut can be changed
  in Settings, Shortcuts.

## Requirements

- Windows 10 or 11.
- Play in **borderless windowed** or windowed mode. Exclusive fullscreen hides every overlay.
- Stereo headphones give left and right only. For ahead and behind, set up the Surround helper (a free virtual
  cable such as VB-CABLE set to 7.1, or a surround USB headset with its own 7.1 driver).

Halo reads the sound Windows is already playing. It doesn’t modify the game. Audio analysis and saved clips
stay on your PC. Halo goes online to check for updates, fetch game pictures you select from Steam and download
the optional sound recognition model when you enable it.
If a game has its own sound visualizer (Fortnite's Visualize Sound Effects), use that too.

## Install

Download `Halo_x.y.z_x64-setup.exe` from the latest release and run it, or install it from FrozenKingdom / OneStop. Halo updates itself from this page.
