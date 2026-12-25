# WAVEWERK – Pushing the Limits of SID

**A Commodore 64 audio demo by FAIRTHWERK**

What can one SID do with a full vocal track? WAVEWERK plays all 2 minutes and 58 seconds of **THE LAST HUMAN SIGNAL** by **BEATLOST PROJECT** at approximately 44 kHz in mono on a standard-speed PAL Commodore 64.

The same program and audio stream work with both the MOS 6581 and the MOS 8580. The player detects the SID at startup and highlights the selected model in green.

![WAVEWERK running on the Commodore 64](Fairthwerk%20-%20Wavewerk-400x300.jpg)

## Run it in VICE

Download and extract the repository ZIP, or download both [Signal-Universal.prg](./Signal-Universal.prg) and [Signal-Universal.reu](./Signal-Universal.reu). The PRG contains the player. The REU image contains the music and the display.

1. Open **VICE x64sc** and select **PAL** at normal speed. Turn off Warp.
2. Choose **reSID 6581** or **reSID 8580**. Enable SID filters and leave DigiBoost off.
3. Enable the **RAM Expansion Unit (REU)**, set its size to **8192 KiB**, and attach `Signal-Universal.reu`. Leave image write-back off.
4. Set PRG autostart to **Inject** and autostart `Signal-Universal.prg`.

After about two seconds, the player displays the detected model beside **CHECKING SID**. Two seconds later, the main screen appears and playback begins.

| Control | Action |
| --- | --- |
| No key held at startup | Detect the SID automatically |
| Hold **1** at startup | Use the 6581 playback profile |
| Hold **2** at startup | Use the 8580 playback profile |
| **Space** after the song ends | Replay the track with the same profile |

The number keys select a playback profile. To change the emulated chip itself, change the SID model in VICE before starting the demo.

If you see **CHECK MUSIC.REU**, check that the REU is enabled, sized to 8192 KiB and loaded with the matching `Signal-Universal.reu` image. Then restart the PRG.

## How it works

WAVEWERK builds on Mahoney’s SID digi technique. The player writes carefully chosen values to the SID’s volume and filter mode register (`$D418`) to reproduce the waveform.

**One stream, two SID models.** The encoder on the PC selects a pair of register values for each output sample, one for each SID model. It stores the pair’s index as a single byte. The C64 uses one of two 256-byte lookup tables to translate each index into a register write during playback.

**Timing and noise shaping.** The encoder accounts for the time between register writes and tracks the quantisation error for each SID model. The REU supplies groups of indices via DMA while the 6510 drives the SID and updates the progress bar on the 320 × 200 display.

**Audio format.** This Universal release uses an uncompressed stream of SID indices, one byte per output sample. It does not use DVQ compression. Converting the original stereo recording to mono and quantising it for the SID is a lossy process.

## Credits

- **Code and playback engine** — FAIRTHWERK
- **Music** — BEATLOST PROJECT
- **Track** — THE LAST HUMAN SIGNAL
- **Original SID digi technique** — Pex “Mahoney” Tufvesson

*One Commodore. One megahertz. One SID. One complete song.*

© 2026 FAIRTHWERK
