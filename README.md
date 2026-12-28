# Slam

**Loud down, quiet up, in three bands at once.**

Slam is a VST3 multiband compressor in the spirit of OTT. A little adds density and detail, a lot flattens everything, and a spectral mode does it frequency by frequency for the cleanest result.

![The Slam window](images/slam.png)

## What it does

- **Upward and downward compression** in three bands, up to ten stages in a row
- **Spectral compression** that pushes down harsh tones and leaves the rest alone
- **A free chain in every band:** compressors, spectral, shapers and clippers, in any order
- **A clipper at the end** that catches the peaks between the samples too, with a knee from hard to soft and a scope that shows what it cuts
- **Dice** that make something new out of the sound you have, with locks and undo
- **A / B with matched loudness**, so the louder one doesn't win

| Open a band | See what is cut |
|---|---|
| ![A band with its chain of modules](images/band.png) | ![The Out clip scope](images/clip.png) |

## Download

**[Get the latest version](../../releases)** (under *Assets*)

| | |
|---|---|
| **Windows** | Windows 10 or 11, 64-bit, and a DAW that runs VST3 plugins |
| **Mac** | Apple Silicon or Intel, and a DAW that runs VST3 plugins (so not Logic or GarageBand). New: tried on just one Mac outside of automatic tests so far |

### Installing on Windows

1. Close your DAW and run the setup file.
2. Windows may say it protected your PC, because the installer isn't signed yet. Click **More info**, then **Run anyway**.
3. Open your DAW and put Slam on a track. If it isn't in the list, let the DAW scan for plugins again.

### Installing on a Mac

1. Close your DAW, open the zip and double-click **Install Slam.pkg**.
2. macOS will block it, because it isn't signed with a paid Apple account yet. Close that message, go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. On macOS 12 or older it's **System Preferences > Security & Privacy**.
3. Open your DAW and put Slam on a track. If it isn't in the list, let the DAW scan for plugins again.

**Mac testers wanted:** please [tell me how it went](../../issues/new/choose), also when it just works.

A one-page guide comes with it, and the first time you open Slam it shows you around.

## Start here

1. Put it on drums, a bass, a synth or a whole bus.
2. Turn **Depth** up until it's too much, then back a little.
3. Add **Stages** for louder and denser.
4. Click a band to open it, or press **Dice** and see what happens.

## Feedback

**[Report a problem or share an idea](../../issues/new/choose)**

For a problem, click **Save report** at the bottom left of Slam and drag the file it saves into your post. If your DAW crashed, open the project again first. The report holds your settings, your DAW and your system. It has no audio and no names, and Slam never sends anything by itself. Posts here are public, so please don't attach unreleased music.

This is a test version, so expect a few rough edges.
