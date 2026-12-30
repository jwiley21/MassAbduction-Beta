# Mass Abduction beta

A saturation and dynamics plug-in by **Terrestrial Audio**. Start with a kick, sub or drum bus. MASS adds density and grit. HEAT takes the sound from round and dark to bright and biting.

## Download 0.2.1

[Get the latest beta and checksums](https://github.com/jwiley21/MassAbduction-Beta/releases/tag/v0.2.1-beta.1) and follow the [installation guide](INSTALL.md).

| System | Download |
|---|---|
| Windows x64, VST3 | `Windows-x64.zip` |
| Mac, Intel or Apple silicon, VST3 and AU | `macOS-Universal.pkg` for installation or `macOS-Universal.zip` for manual copying |

Choose one file. The two automatic GitHub source archives contain only these guides. The Windows build is unsigned. The Mac installer is unsigned and the plug-ins are ad-hoc signed without notarization. Some systems may block them. Keep your security protections on.

**Coming from 0.1.0?** Bounce a reference and save a copy of your project first. Settings and automation carry over. The stronger MASS curve and wider HEAT range change the sound. In SETTINGS, check that the version reads 0.2.1.

## First sound

Put it on a bass or drum bus. Set **MASS 30** and leave **HEAT at 50**.

| Control | What it does |
|---|---|
| MASS | How much. 0 is untouched, 15 warm, 30 heavier, 50 thick, 75 biting, 100 destroyed |
| HEAT | What kind. 0 round and dark, 100 bright and biting. Needs some MASS |
| OUTPUT | Final level. Watch OUT for overloads when boosting |
| SETTINGS | MIX for parallel processing, Auto Gain, reduced motion, build number |
| BYPASS | The untouched input, in time and at its original level |

Shift-drag for fine adjustment, double-click to reset, click a knob value to type.

Click the IN or OUT meter to reset the held sample peaks. Auto Gain controls wet peaks before MIX and OUTPUT. Leave headroom for peaks between samples. For true-peak readings, use a separate meter after the plug-in.

## What to listen for

Use a set you know well. Use BYPASS to compare at matched loudness. Try MASS at 15, 30, 50 and 75, with HEAT at 0, 50 and 100.

1. **Kick.** Does the punch survive at 30? Where does it turn flat?
2. **Sub.** Is the fundamental still solid? Can you hear it better on small speakers?
3. **Drum bus.** Glue or mush? What happens to cymbals at HEAT 100?
4. **Lead, synth or vocal.** Presence or harshness?
5. **Whole mix, MASS 5 to 20.** Does the stereo image stay put?
6. **Quiet breakdown, then the drop.** Does the drop land at the right level? The breakdown is expected to come up somewhat at higher MASS. Is it too much?

## What to check

- Leave a second of silence before a loud kick or sub. Does the first hit arrive at full strength?
- Sweep MASS from 0 to 100 and back to 15. Sweep HEAT next. Listen for jumps or a delayed swell.
- Automate MASS, HEAT, OUTPUT and BYPASS, slowly and in jumps. Any clicks?
- Use two or more instances, one with its window open.
- Save the set, quit Live, reopen. Same sound, same settings?
- Export audio and compare it with playback.
- Resize the window, move it to another display, close and reopen it.
- Change sample rate and buffer size.

Stay with one format per Live set. The VST3 is the main one.

## Feedback

Include these details with your feedback. Issues here are public, so leave out personal details and unreleased audio.

```
Build number (SETTINGS panel):
Computer model, Apple silicon / Intel / PC:
macOS or Windows version:
Live version and edition:
Format: VST3 / AU          Sample rate:        Buffer:
Installed with: pkg / zip      Any security warning (exact words):

Best thing about it:
Worst thing about it:
Settings and source where it shone:
Settings and source where it failed:

Problem report
What happened, and what you expected:
Steps to repeat, from an empty set:
Every time, or sometimes:
```

A screenshot of the plug-in helps. Check it for private information before posting.
