# Install, go back, remove

Save a copy of any project using an earlier beta, then quit Ableton Live and other audio apps. Use the same plug-in format when upgrading.

## Check the download (recommended)

Compare the SHA-256 for your file with the value on the [release page](https://github.com/jwiley21/MassAbduction-Beta/releases).

- Mac, in Terminal: type `shasum -a 256 ` with a space, drag the file in, press Return.
- Windows, in PowerShell: `Get-FileHash <file>`

If they differ, do not install it.

## Mac

You need macOS 10.13 or newer on Intel, 11 or newer on Apple silicon. Use one installation method. If you switch to the installer, remove any earlier manual copies from your user plug-in folders first.

**Installer (easiest).** Open the `.pkg`. It installs for all users and asks for your Mac password, as Apple's installer always does:

- VST3 in `/Library/Audio/Plug-Ins/VST3`
- Audio Unit in `/Library/Audio/Plug-Ins/Components`

**By hand.** Use the `.zip` instead, not as well. In Finder choose Go > Go to Folder, enter `~/Library/Audio/Plug-Ins`, and copy `Mass Abduction.vst3` into `VST3`. Copying `Mass Abduction.component` into `Components` is optional. Create a folder if it is missing.

**If macOS blocks it.** Expect this. The plug-ins are ad-hoc signed, the installer is unsigned, and neither is notarised by Apple. The supported way to allow one item: try to open it once, then **System Settings > Privacy & Security > Open Anyway** ([Apple's instructions](https://support.apple.com/guide/mac-help/mh40616/mac)). With the ZIP, Live itself may trigger the message when it scans.

Some Macs, especially managed ones, refuse completely. Then stop and tell us. Please do not switch off Gatekeeper or any other protection, and stop if macOS reports malware or a damaged file.

## Windows

You need 64-bit Windows 10 or 11. Extract the ZIP and copy the whole folder `Mass Abduction.vst3` to `C:\Program Files\Common Files\VST3`. Windows asks for permission.

The file is not code signed. If Smart App Control on Windows 11 blocks it, there is no exception for single files. Please leave protection on and tell us.

## Find it in Live

Settings > Plug-Ins: turn on **Use VST3 Plug-In System Folders**, hold **Option** (Mac) or **Alt** (Windows) and click **Rescan**. Search for *Mass Abduction*. Click the gear in the plug-in and check the version against your download.

## Go back to an older beta

Quit Live and reinstall the [previous beta, 0.2.2](https://github.com/jwiley21/MassAbduction-Beta/releases/tag/v0.2.2-beta.1), or [0.1.0](https://github.com/jwiley21/MassAbduction-Beta/releases/tag/v0.1.0-beta.1), using the same installation method. Check the version in SETTINGS.

## Remove

Quit Live, delete these wherever they exist, then rescan:

```
/Library/Audio/Plug-Ins/VST3/Mass Abduction.vst3
/Library/Audio/Plug-Ins/Components/Mass Abduction.component
~/Library/Audio/Plug-Ins/VST3/Mass Abduction.vst3
~/Library/Audio/Plug-Ins/Components/Mass Abduction.component
C:\Program Files\Common Files\VST3\Mass Abduction.vst3
```

The plug-in writes no other files. Sets that used it keep their settings and find it again after a reinstall.
