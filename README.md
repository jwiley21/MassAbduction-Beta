# Mass Abduction beta

Private tester downloads for **Mass Abduction**, a saturation and dynamics plug-in by Terrestrial Audio. Thank you for testing.

1. Open [**Releases**](../../releases) and take the newest one.
2. Mac: download the file ending in `macOS-Universal.pkg`. Windows: the one ending in `Windows-x64.zip`. Ignore the two "Source code" files GitHub adds; they only contain this page.
3. Follow [INSTALL.md](INSTALL.md). This beta is not notarised or code signed, so your computer may warn about it or refuse it.

Please keep the files to yourself. The beta is unlocked, works offline and sends nothing.

## First sound

Put it on a bass or drum bus. Set **MASS 30** and leave **HEAT at 50**.

| Control | What it does |
|---|---|
| MASS | How much. 0 is untouched, 15 warm, 30 heavier, 50 thick, 75 biting, 100 destroyed |
| HEAT | What kind. 0 round and dark, 100 bright and biting. Needs some MASS |
| OUTPUT | Final level. No limiter, so watch the red lamp |
| SETTINGS | MIX for parallel processing, Auto Gain, reduced motion, build number |
| BYPASS | The untouched input, in time and at its original level |

Shift-drag for fine adjustment, double-click to reset, click a number to type.

## What to listen for

Use a set you know well. Auto Gain keeps the level close, so BYPASS is a fair comparison. Try MASS at 15, 30, 50 and 75, with HEAT at 0, 50 and 100.

1. **Kick.** Does the punch survive at 30? Where does it turn flat?
2. **Sub.** Is the fundamental still solid? Can you hear it better on small speakers?
3. **Drum bus.** Glue or mush? What happens to cymbals at HEAT 100?
4. **Lead, synth or vocal.** Presence or harshness?
5. **Whole mix, MASS 5 to 20.** Does the stereo image stay put?
6. **Quiet breakdown, then the drop.** Does the drop land at the right level? The breakdown is expected to come up somewhat at higher MASS. Is it too much?

## What to check

- Automate MASS, HEAT, OUTPUT and BYPASS, slowly and in jumps. Any clicks?
- Use two or more instances, one with its window open.
- Save the set, quit Live, reopen. Same sound, same settings?
- Export audio and compare it with playback.
- Resize the window, move it to another display, close and reopen it.
- Change sample rate and buffer size.

Stay with one format per Live set. The VST3 is the main one.

## Feedback

Send this to Jackson, or open an issue here:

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

A screenshot or a short bounce helps. On a Mac, crash reports are in Console > Crash Reports.
