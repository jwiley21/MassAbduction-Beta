# Mass Abduction beta

A saturation and dynamics plug-in by **Terrestrial Audio**. Start with a kick, sub or drum bus. MASS adds density and grit. HEAT takes the sound from round and dark to bright and biting.

## Download 0.3.0

[Get the latest beta and checksums](https://github.com/jwiley21/MassAbduction-Beta/releases/tag/v0.3.0-beta.1) and follow the [installation guide](INSTALL.md).

| System | Download |
|---|---|
| Windows x64, VST3 | `Windows-x64.zip` |
| Mac, Intel or Apple silicon, VST3 and AU | `macOS-Universal.pkg` for installation or `macOS-Universal.zip` for manual copying |

Choose one file. The two automatic GitHub source archives contain only these guides. The Windows build is unsigned. The Mac installer is unsigned and the plug-ins are ad-hoc signed without notarization. Some systems may block them. Keep your security protections on.

**New in 0.3.0** The wider window puts MIX and AUTO GAIN directly below the knobs. Click the gear for motion settings, wet gain and the build number. The plug-in keeps the 0.2.2 sound, parameter IDs and automation.

**Coming from 0.2.1?** A running groove sounds the same. First hits after a pause come out louder at high MASS, and so do channels above 0 dBFS.

**Coming from 0.1.0?** Bounce a reference and save a copy of your project first. Settings and automation carry over. The stronger MASS curve and wider HEAT range change the sound.

After installing, click the gear and check that the version reads 0.3.0.

## First sound

Put it on a bass or drum bus. Set **MASS 30** and leave **HEAT at 50**.

| Control | What it does |
|---|---|
| MASS | How much. 0 is untouched, 15 warm, 30 heavier, 50 thick, 75 biting, 100 destroyed |
| HEAT | What kind. 0 round and dark, 100 bright and biting. Needs some MASS |
| OUTPUT | Final level. Watch OUT for overloads when boosting |
| MIX | Blend the original and processed sound, from 0% (dry) to 100% (wet) |
| AUTO GAIN | Match the processed level to the input before MIX and OUTPUT |
| Gear | Reduce motion, check the wet gain adjustment and see the build number |
| BYPASS | The untouched input, in time and at its original level |

Shift-drag for fine adjustment, double-click to reset, click a knob value to type.

Click the IN or OUT meter to reset the held sample peaks. Auto Gain controls wet peaks before MIX and OUTPUT. A channel above 0 dBFS can stay above 0 dBFS. Leave headroom for peaks between samples. For true-peak readings, use a separate meter after the plug-in.

## What to listen for

Use a set you know well. Use BYPASS to compare at matched loudness. Try MASS at 15, 30, 50 and 75, with HEAT at 0, 50 and 100.

1. **Kick.** Does the punch survive at 30? Where does it turn flat?
2. **Sub.** Is the fundamental still solid? Can you hear it better on small speakers?
3. **Drum bus.** Glue or mush? What happens to cymbals at HEAT 100?
4. **Lead, synth or vocal.** Presence or harshness?
5. **Whole mix, MASS 5 to 20.** Does the stereo image stay put?
6. **Quiet breakdown, then the drop.** Does the drop land at the right level? The breakdown is expected to come up somewhat at higher MASS. Is it too much?

## What to check

- Stop a drum loop for half a bar, once in silence and once with a reverb tail or vinyl noise running on. Is the next hit as strong as it should be? At MASS 100 it is louder than the hits inside the loop. Does it stick out?
- Push a channel to about +6 dBFS and set MASS to 3, then 30. Is it as loud as BYPASS?
- Sweep MASS from 0 to 100 and back to 15. Sweep HEAT next. Listen for jumps or a delayed swell.
- Automate MASS, HEAT, OUTPUT and BYPASS, slowly and in jumps. Any clicks?
- Use as many instances as your set needs, one with its window open. How is the CPU load?
- Save the set, quit Live, reopen. Same sound, same settings?
- Export audio and compare it with playback.
- Resize the window, move it to another display, close and reopen it.
- Change sample rate and buffer size.

Stay with one format per Live set. The VST3 is the main one.

## Feedback

Include these details with your feedback. Issues here are public, so leave out personal details and unreleased audio.

```
Build number (gear menu):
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
