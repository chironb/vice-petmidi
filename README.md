# VICE with the PET MIDI interface (Chiron-Studios)

This repository does not contain VICE itself. It contains:

* `vice-petmidi.patch` - the changes that add a W65C51 ACIA MIDI interface to the PET emulator (`xpet`)
* `.github/workflows/build-windows.yml` - a recipe that makes GitHub build a Windows version of VICE with that patch applied

## What the patch adds

* A "PET MIDI interface" emulating the ACIA card on the CSEXI expansion port.
  * Registers at one of the I/O slots `$8800`-`$8F00` (default `$8E00`, the card's `/IO1`), 4 registers mirrored over the 256 byte slot.
  * The baud rate comes from the ACIA crystal (default 6,000,000 Hz) and the baud bits of the control register, like on the card: 6 MHz / (16 x 12) = 31,250 baud when the control register selects "9600".
  * The interrupt output goes to `/NMI` (default) or `/IRQ`.
  * It is connected to VICE's normal MIDI in / MIDI out devices.
* Settings page: Settings -> I/O extensions -> PET MIDI interface.
* Command line options: `-petmidi`, `+petmidi`, `-petmidiaddress`, `-petmidiirq`, `-petmidicrystal`, `-midiin`, `-midiout`.

## Getting a Windows build

1. Put the files of this repository in your own GitHub repository (private is fine).
2. Open the repository's **Actions** tab, pick **Build VICE for Windows (PET MIDI)**, press **Run workflow**.
3. When the run has finished (it takes a while), open it and download the artifact **vice-gtk3-win64-petmidi**.
4. Unzip it and run `xpet.exe` (inside the unzipped folder).

If the run fails, open the failed step and copy the last lines of its log.
