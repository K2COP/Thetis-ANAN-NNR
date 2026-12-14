# Thetis ANAN NNR

**The official Thetis by Richie (MW0LGE) for ANAN / Apache Labs and other OpenHPSDR radios, with WDSP Neural Noise Reduction (NNR) added.**

Latest release: **v2.10.3.15-nnr2**, based on the official Thetis **v2.10.3.15**.

> **Have a Hermes Lite 2?** This is not the one for you. Use **[Thetis HL2 NNR](https://github.com/K2COP/OpenHPSDR-Thetis)** instead. It's built on mi0bot's Thetis, which is the version that supports the HL2.

➡️ **[Download from the Releases page](../../releases)**

- **Installer (recommended):** `Thetis-NNR-ANAN-v2.10.3.15-nnr2-x64.msi`
- **Portable zip (try it without installing):** `Thetis-NNR-ANAN-v2.10.3.15-nnr2-x64.zip`. See [Try it without installing](#try-it-without-installing-portable-zip).

> **⚠️ Untested on ANAN hardware — use at your own risk.**
> This build has not yet been tested on air with an ANAN radio. I'll test it as soon as my ANAN is set up, and remove this notice then.
>
> **Why we expect it to work:**
> - **The NNR code is already in use on air.** It's the same code as [Thetis HL2 NNR](https://github.com/K2COP/OpenHPSDR-Thetis), which has been working on a Hermes Lite 2 since November 2026. The added lines were checked to match the HL2 build line for line.
> - **The base code is nearly identical.** The WDSP noise-reduction library in Richie's Thetis and in mi0bot's HL2 version differ in only two minor files, neither of them used by NNR.
> - **It compiles cleanly.** The automated build finishes with no errors.
> - **NNR only touches received audio.** It doesn't change transmit, PureSignal, power output or how Thetis talks to the radio, and when NNR is off the receive path is exactly as in Richie's Thetis.
> - **It installs alongside your current Thetis** with its own folder and settings database, so it can't change your existing setup. Uninstalling removes it cleanly.
>
> **Not yet checked on an ANAN:** NNR's CPU load on your PC, and the NR button on the Andromeda / G2 front panel. If you try it, please report what you find in [Issues](../../issues).

---

## Why this exists

NNR is the neural-network noise reduction that Warren Pratt (NR0V) added to WDSP, the DSP library at the heart of Thetis. If you have heard it, you know: it pulls voices and CW out of the noise in a way the older noise reductions can't, and the band goes *quiet*.

The official Thetis doesn't have NNR yet. It was too good to wait for, so I (K2COP) added it to Richie's Thetis myself and am sharing it here. The same NNR is also available for the Hermes Lite 2 in [Thetis HL2 NNR](https://github.com/K2COP/OpenHPSDR-Thetis).

This is **not** an official release by Richie. It is Richie's v2.10.3.15 with NNR added and nothing else changed. If an official Thetis with NNR is released, that should take priority over this one.

## What's added

- **NNR (Neural Noise Reduction)** from official TAPR WDSP 2.11, built from source into `wdsp.dll`, with all four of Warren's models:

  | Model | For | Notes |
  |---|---|---|
  | **Voice – Standard** | SSB, AM, FM, digital | Lighter on the CPU |
  | **Voice – Premium** | SSB, AM, FM, digital | Larger network, best results, more CPU |
  | **CW – Standard** | CWL / CWU | Lighter on the CPU |
  | **CW – Premium** | CWL / CWU | Larger network, more CPU |

- **The model follows the mode automatically:** the CW model in CWL/CWU, and the Voice model in every other mode. You only choose Standard or Premium for each.
- An **NNR** entry in the DSP menu, on the front-panel **NR** button (including the Andromeda / G2 front panel's NR button), and a **Setup → DSP → NNR** tab.
- **CAT:** NNR can be turned on with the existing `ZZNE` (RX1) / `ZZNF` (RX2) commands. CAT only uses numbers, so NNR's code is `ZZNE5;` / `ZZNF5;` (`0` = off, `1`–`4` = NR1–NR4).
- **CAT, Standard/Premium:** `ZZNI` (RX1) / `ZZNJ` (RX2). `ZZNI1;` = Premium, `ZZNI0;` = Standard, `ZZNI;` reads it back. It changes the model for the current mode (the CW model in CWL/CWU, the Voice model in other modes), the same as picking it on the Setup NNR tab.
- **MIDI (Midi2Cat):** "Noise Reduction NNR On Off" and "Rx2 Noise Reduction NNR On Off", plus "NNR Standard/Premium" and "Rx2 NNR Standard/Premium" toggles.
- **TCI:** TCI clients are told when NNR is on. TCI has no name for NNR, so it is sent as the next noise-reduction number after NR4.
- The title bar reads **"MW0LGE + NNR (K2COP)"**, so you can always tell which Thetis is running.

Everything else (radio support, PureSignal, the Database Manager, TCI, skins and the rest) is exactly as in Richie's v2.10.3.15.

## ⚠️ Back up your database first — and keep doing it

Thetis keeps all your settings in a database. Before installing, and regularly after that:

1. In Thetis, open **Database Manager** from the menu bar.
2. Click **Take backup now**.
3. While you're there, turn on **Backup On Start-Up** and/or **Backup On Shut-Down** for your database, so a backup is taken automatically every time.

Backups live in `%APPDATA%\OpenHPSDR\Thetis-x64\DB\` and can be restored from the same Database Manager window. **Always** take a backup before installing a new Thetis build, this one or anyone else's.

## Installing

1. Download `Thetis-NNR-ANAN-v2.10.3.15-nnr2-x64.msi` from the [Releases page](../../releases).
2. Double-click it. Windows SmartScreen will warn you because the installer isn't code-signed: click **More info → Run anyway**.
3. Follow the installer. It needs Windows 10/11 64-bit with .NET Framework 4.8, which Windows already includes. The Visual C++ runtime is **included** in the installer, so there's nothing else to install.
4. **Upgrading from an earlier Thetis ANAN NNR?** Uninstall it first (Settings → Apps). The new one has the same version number, so the installer can't replace it by itself. Your settings database is kept.

**It installs alongside your other Thetis installs, and won't replace them.** It goes into `C:\Program Files\OpenHPSDR\Thetis-ANAN-NNR`, separate from the official Thetis and from Thetis HL2 NNR. You can keep all of them and switch between them.

The installer makes one shortcut, **Thetis-ANAN-NNR**, on the desktop and in Start → OpenHPSDR → Thetis-ANAN-NNR. It starts Thetis with its own database (`-dbid:ANAN-NNR`), so the official Thetis never sees NNR settings.

To uninstall, go to **Settings → Apps → Thetis ANAN NNR**. Your databases are kept.

## Try it without installing (portable zip)

If you'd rather not run an installer, download `Thetis-NNR-ANAN-v2.10.3.15-nnr2-x64.zip` instead. It's the same program as the MSI, just not installed. Full steps are in `README-FIRST.txt` inside the zip. In short:

1. **Back up your database** in your current Thetis (see above).
2. **Unblock the zip before extracting it:** right-click the zip → **Properties** → tick **Unblock** (if shown) → OK. Otherwise Windows may block the DLLs.
3. **Extract it to a new folder**, e.g. `C:\Thetis-ANAN-NNR`. Don't extract over an existing Thetis.
4. **Install the Microsoft VC++ x64 runtime** from [aka.ms/vs/17/release/vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe), unless a Thetis installer has been run on this PC before. Without it, Thetis stops at startup with a `channelmaster.dll` error.
5. **Make a shortcut:** right-click `Thetis.exe` → **Send to → Desktop (create shortcut)**. In the shortcut's **Properties → Target**, add ` -dbid:ANAN-NNR` after the closing quote:
   ```
   "C:\Thetis-ANAN-NNR\Thetis-NNR-ANAN-v2.10.3.15-nnr2\Thetis.exe" -dbid:ANAN-NNR
   ```
   This is the same database the installer's shortcut uses, so your settings carry over if you install the MSI later.
6. **Allow the Windows Firewall prompt** on first run (at least Private networks). Thetis needs it to find the radio. The installer adds these rules itself; the zip can't.

To remove it, delete the folder and the shortcut.

## Bringing over your existing settings

On first run, Thetis-ANAN-NNR starts with a blank database. To copy your existing setup instead of setting everything up again:

1. **In your normal Thetis:** open **Database Manager**, highlight your active database, and click **Duplicate the database**. Then close that Thetis.
2. **In Thetis-ANAN-NNR:** open **Database Manager**. The copy now appears under **Available Databases**. Highlight it, click **Make the database active**, and restart Thetis if it asks.

Your original database is left untouched and stays with your normal Thetis. Keep one database for each Thetis build, and don't point your old Thetis at the NNR copy.

(Alternative: **Export the selected database** in your normal Thetis, then **Import into the active database** in Thetis-ANAN-NNR.)

## Turning NNR on

Any of these work:

- **NR button:** press it repeatedly. It steps NR → NR2 → NR3 → NR4 → **NNR** → off. Stop when it reads **NNR**.
- **DSP menu:** choose **NNR** (for RX1 or RX2).
- **CAT:** send `ZZNE5;` (RX1) or `ZZNF5;` (RX2). This is NNR's CAT code.

That's it. The Voice or CW model is picked for you from the mode.

### Standard or Premium, and the mask floor

Open the settings by **right-clicking the NR button while it shows NNR**, or go to **Setup → DSP → NNR** (the last tab). Each receiver has:

- **Voice model:** Standard or Premium.
- **CW model:** Standard or Premium.
- **Mask floor** (−50 to −10 dB, default −25): how far NNR is allowed to push the noise down. Lower (e.g. −40) means deeper suppression but can sound more processed. Higher (e.g. −15) means a more natural sound with a little more noise left in. Most of the difference is between −10 and −25; below that the change is smaller, especially with Standard.

Start with **Premium**. If the audio crackles or the CPU is struggling, switch to **Standard**.

### Set the AGC Gain properly

NNR works before the AGC. If the **AGC Gain** slider is set too high, the AGC turns the leftover noise back up during quiet moments, and NNR (and especially the mask floor) seems to do nothing. With the AGC on and no one talking, lower **AGC Gain** until the band noise just starts to drop, then go a little lower. Or set AGC to **Fixed** while comparing settings.

## Good to know

- **CPU:** NNR is a neural network and uses much more CPU than NR1–NR4. Premium uses the most. Using NNR on both RX1 and RX2 doubles the load.
- **One noise reduction at a time:** NNR replaces NR1–NR4, the same way they replace each other.
- **In SSB, CW and digital modes,** NNR takes over the front of the receive chain (Warren's design in WDSP 2.11). While it's on, the **RX EQ** and **SNB** are bypassed. They come back as soon as you turn NNR off. In AM and FM, NNR runs after the demodulator instead.
- **TCI clients** don't know about NNR yet. Some apps may show it as a plain NR on/off, or not at all.
- **Tested:** the same NNR code is in use on air in Thetis HL2 NNR. This ANAN build compiles cleanly, but has not yet been tested on air with an ANAN radio.
- **Support:** please **don't** contact Richie about NNR in this build. He didn't make it. Open an [issue here](../../issues) instead.

## Building from source

The NNR work is on the [`nnr-anan`](../../tree/nnr-anan) branch. Every push is built by GitHub Actions (`.github/workflows/build-nnr.yml`) with Visual Studio's MSBuild and WiX v3, producing both the MSI and a plain zip of the program folder.

To build it yourself, open `Project Files/Source/Thetis_VS2026.sln` in Visual Studio 2026 and build **Release | x64**. The installer project is `Project Files/Source/Thetis-Installer` (WiX Toolset v3).

NNR code changes:

- `Project Files/Source/wdsp/` — Warren's NNR files from TAPR WDSP 2.11 (`nnr.*`, `nnet.*`, `nnio.*`, `nnrbypass.*`, `nnr_model_0..3.c`), merged into Thetis's WDSP alongside its NR3/NR4.
- `Project Files/Source/Console/` — `radio.cs`, `dsp.cs`, `console.cs`, `setup.cs`, CAT, TCI and Midi2Cat wiring.

## Credits

- **Warren Pratt, NR0V** — WDSP, and the NNR algorithm and models ([TAPR/OpenHPSDR-wdsp](https://github.com/TAPR/OpenHPSDR-wdsp)).
- **Richie Samphire, MW0LGE** — Thetis ([ramdor/Thetis](https://github.com/ramdor/Thetis)), on which this is built, and the Thetis/PowerSDR developers before him (Doug Wigley W5WC, FlexRadio Systems and others).
- The deskHPSDR (DL1BZ) and piHPSDR NNR integrations were used as references.
- NNR integration into Thetis: **K2COP**.

## License

Thetis and WDSP are free software under the **GNU General Public License v2** (see [LICENSE](LICENSE)). This build is a modified version of Richie's Thetis, distributed under the same license, and its full source is in this repository. The dual-licensing statement in [LICENSE-DUAL-LICENSING](LICENSE-DUAL-LICENSING) applies only to Richie Samphire's own code.

**No warranty.** Use at your own risk. Back up your database, and check your power output after installing any new Thetis build.

---

*Richie's original README for v2.10.3.15 follows.*

See LICENSE and LICENSE-DUAL-LICENSING for licensing details.

# This project is now archived - 2nd April 2026

This fork of the original Thetis, which I started tinkering with in 2019, has now been archived. I will not be performing maintenance or adding features to it for the foreseeable future. Whilst I may return to it from time to time for minor fixes and/or if I develop something for personal use that I feel may also benefit others, active development has stopped.

There are a number of technical issues that would need to be addressed in order to take the project forward. The codebase still depends on an older .NET Framework version (4.8), which is increasingly outdated and is beginning to fall out of support with other libraries used by the project. Rendering is also based on SharpDX, which is itself an archived project. Although moving to a more modern rendering engine would be desirable, many suitable replacements do not properly support the older .NET Framework this fork relies on.

Work on multiple RX slices is also on hold, as that would require a rewrite of the display engine. Given that the current display engine is based on SharpDX, it would not seem prudent to invest that effort into an archived and outdated library.

The project is gradually falling behind, and bringing it up to date would require a substantial amount of rework. I have therefore decided to archive this repository and focus my efforts elsewhere. Thetis is hopefully a better experience than it once was, and with recent milestones now reached, including TCI audio/IQ streaming, the voice keyer, and radio network/detection improvements, I feel this is a good point to call it "done".

Cheers to all who have enjoyed the ride, helped test, and found bugs. With the progression of AI, perhaps in a few years we will be able to ask it to 'modernise the project'. Time will tell.

73  
MW0LGE - Richie


# Latest Release v2.10.3.13 - 1st April 2026
https://github.com/ramdor/Thetis/releases/tag/v2.10.3.13

# Latest Release v2.10.3.5 December, 24th 2023
https://github.com/ramdor/Thetis/releases/tag/v2.10.3.5

# 2.10.3.4 (2023-19-11)
https://github.com/ramdor/Thetis/releases/tag/v2.10.3.4

# 2.10.3.3 (2023-03-11)
https://github.com/ramdor/Thetis/releases/tag/v2.10.3.3

# 2.10.3.2 (2023-03-11)
https://github.com/ramdor/Thetis/releases/tag/v2.10.3.2

# 2.10.3.1 (2023-03-11)
https://github.com/ramdor/Thetis/releases/tag/v2.10.3.1

# 2.10.3 (2023-02-11)
https://github.com/ramdor/Thetis/releases/tag/v2.10.3

# 2.10.2.2 (2023-13-10)

# 2.10.2.1 (2023-11-10)

# 2.10.2 (2023-11-10)

# 2.10.0 (2023-19-06)

# 2.9.0 (2022-03-04)
See [ Thetis Change Log ](https://github.com/TAPR/OpenHPSDR-Thetis/blob/master/Thetis%20v2.9.0%20Change%20Log.pdf) for more details.

# 2.8.11 (2020-20-10)
See [ Thetis Change Log ](https://github.com/TAPR/OpenHPSDR-Thetis/blob/master/Thetis%20v2.8.11%20Change%20Log.pdf) for more details.

# 2.8.9 (2020-13-10)
See [ Thetis Change Log ](https://github.com/TAPR/OpenHPSDR-Thetis/blob/master/Thetis%20v2.8.9%20Change%20Log.pdf) for more details.

# 2.8.8 (2020-10-10)
See [ Thetis Change Log ](https://github.com/TAPR/OpenHPSDR-Thetis/blob/master/Thetis%20v2.8.8%20Change%20Log.pdf) for more details.

# 2.8.7 (2020-10-7)
See [ Thetis Change Log ](https://github.com/TAPR/OpenHPSDR-Thetis/blob/master/Thetis%20v2.8.7%20Change%20Log.pdf) for more details.

# 2.8.6 (2020-10-6)
See [ Thetis Change Log ](https://github.com/TAPR/OpenHPSDR-Thetis/blob/master/Thetis%20v2.8.6%20Change%20Log.pdf) for more details.

# 2.7.0 Not Officially Released

# 2.6.9 (2020-1-24)
See [ Thetis Change Log ](https://github.com/TAPR/OpenHPSDR-Thetis/blob/master/Thetis%20v2.6.9%20Change%20Log.pdf) for more details.

# 2.6.8 (2019-11-3)
See [ Thetis Change Log ](https://github.com/TAPR/OpenHPSDR-Thetis/blob/master/Thetis%20v2.6.8%20Change%20Log.pdf) for more details.

# 2.6.7 (2019-4-29)
- fixed bug where the VOX/DEXP LookAhead feature was enabled when VOX/DEXP was not.
- corrected compatiblity issue with the ANAN-10E. This requires new firmare to be flashed. v10.3
- corrected the Spectrum and Histogram diplay during transmit

# 2.6.6 (2019-4-21)
- corrects issue with EU region using commas
- corrects issue with having out of band frequency on startup
- fixed transmit filter not being displayed when using split

# 2.6.5 (2019-4-18)
- corrected issue with console remaining open after exiting Thetis
- fixed problem of program crashing when recording while transmitting
- fixed problem with program crashing when receiving a bad packet

# 2.6.4 (2019-4-13)
- improved VOX/DEXP features and performance
- QSK cabibility for the ANAN-200D, 7000DLE, and 8000DLE models
- fixed VAC1 startup problem
- fixed VAC2 resampler problem
- added option to use VAC2 on split
- improved TX-RX and RX-TX transistion on voice modes
- transverter T/R relay bug fixed
- added control for BYPS-EXT1-XVTR RX ANT for 7000DLE

  * see "Release Notes for 2-6-4.docx" for detailed information.

# 2.6.0 (2018-4-10)
- added diagnostic LED array
- divided open collector controls into 3 groups (HF-VHF-SWL)
- bug fix for step tune using MIDI

# 2.5.9 (2018-3-29)
- changed "MDECAY" constant to 0.99 in netInterface.c
- added 2Hz step tune choice
- corrected duplicate db import dialogs
- modified behavior of sequence errors so that sequence errors are ignored for seq 0
- changes to VAC includes tooltips for various controls, fix for the Output Ringbuffer latency Monitor control not working, and added the ability to reset the diagnostics
- forced BPF1 into ByPass during transmit if PureSignal is enabled for Orion MkII boards only

# 2.5.8 (2018-3-25)
- changed "MDECAY" constant to 0.9 in netInterface.c
- fixes for VFO A&B Lock 
- NB/NB2 is turned OFF while transmitting when DUP is enabled
- Added 2kHz Tune Step
- Changed ANF behavior so that it is disabled when in CW mode
- Removed the 750Hz CW filter and added a 150Hz CW filter
- Increased display buffer to support larger than 4k displays

# 2.5.7 (2018-3-25)
- spectrum roll-off adjusted to clip 4%
- calls to PeakFwdPower(…) and PeakRevPower(…) moved from netInterface.c to network.c
- skin graphics added for chkRxAnt and chkVFOBLock controls

# 2.5.6 (2018-3-25)
- added MIDI/CAT updates
- added independent VFO Locks

# 2.5.5 (2018-3-24)
- added support for ANAN-7000DLE
- added 'Rx Ant' support

# 2.5.4 (2018-3-22)
- added Audio Adaptive Variable Resampler with monitor tools
