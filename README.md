# VICE with the PET MIDI interface (Chiron-Studios)

This repository does not contain VICE itself. It contains:

* `vice-petmidi.patch` - the **baseline**: the changes that add a W65C51 ACIA MIDI interface to the PET emulator (`xpet`). Never edited after it was proven to work.
* `vice-petmidi-second-voice.patch` - applied on top of the baseline: plays the VIA Timer 1 / PB7 square wave as a second voice
* `.github/workflows/build-windows.yml` - a recipe that makes GitHub build a Windows version of VICE with that patch applied

## What the patch adds

* A "PET MIDI interface" emulating the ACIA card on the CSEXI expansion port.
  * Registers at one of the I/O slots `$8800`-`$8F00` (default `$8E00`, the card's `/IO1`), 4 registers mirrored over the 256 byte slot.
  * The baud rate comes from the ACIA crystal (default 6,000,000 Hz) and the baud bits of the control register, like on the card: 6 MHz / (16 x 12) = 31,250 baud when the control register selects "9600".
  * The interrupt output goes to `/NMI` (default) or `/IRQ`.
  * It is connected to VICE's normal MIDI in / MIDI out devices.
* Settings page: Settings -> I/O extensions -> PET MIDI interface.
* Command line options: `-petmidi`, `+petmidi`, `-petmidiaddress`, `-petmidiirq`, `-petmidicrystal`, `-midiin`, `-midiout`.

## Second voice

PetSynth's second voice is the 6522 VIA's Timer 1 in free-running mode with its square wave on PB7 (`ACR = $D0`, pitch written to `$E844`/`$E845`). Stock VICE leaves it silent. With `vice-petmidi-second-voice.patch`:

* While ACR bits 7 and 6 are both set, the emulator mixes a square wave at `1,000,000 / (2 x (N + 2))` Hz into the PET's sound, where N is the Timer 1 latch. It sits alongside the CB2 (shift register) voice, which is unchanged.
* Settings page: Settings -> I/O extensions -> PET MIDI interface -> "Play VIA Timer 1 / PB7 square wave as a second voice" (on by default).
* Command line: `-pett1voice` (on) and `+pett1voice` (off).
* It is a sound approximation, not a cycle-exact model: the VIA is read once per audio buffer, so pitch changes are heard within a few milliseconds.

Checked in a headless Linux build by recording PetSynth: MIDI notes 48, 60 and 72 gave tones within 0.3% of the note pitch.

## Building the baseline or the second voice

In the **Run workflow** panel there is a tick box, **Include the second voice**. Ticked (the default) builds the second-voice version, whose artifact is named `vice-gtk3-win64-petmidi-voice2`. Unticked builds the baseline (MIDI card only), artifact `vice-gtk3-win64-petmidi`.

## Getting a Windows build

1. Put the files of this repository in your own GitHub repository (private is fine).
2. Open the repository's **Actions** tab, pick **Build VICE for Windows (PET MIDI)**, press **Run workflow**.
3. When the run has finished (about 25 minutes), open it and download the artifact (**vice-gtk3-win64-petmidi-voice2**, or **vice-gtk3-win64-petmidi** for the baseline).
4. Unzip it and run `xpet.exe` (inside the unzipped folder).

If the run fails, open the failed step and copy the last lines of its log.

## Credits

Built by Chiron Bramberger (Chiron-Studios) together with Claude (Anthropic). Claude wrote the VICE patches in this repository and tested them in a Linux build of the emulator. Chiron specified the hardware (the CSEXI expansion and the MIDI card), tested every build on Windows, and owns the project.

VICE itself is by the [VICE Team](https://vice-emu.sourceforge.io/) and is released under the GNU General Public License. This repository only holds the patches and the build recipe.
## License

This project follows VICE's license: the GNU General Public License, version 2 or (at your option) any later version. See the [LICENSE](LICENSE) file. The new source files carry the same notice as VICE's own files.

The latest Windows build is on the [Releases page](https://github.com/chironb/vice-petmidi/releases).
