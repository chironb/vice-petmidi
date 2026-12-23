# VICE with the PET MIDI interface (Chiron-Studios)

## What is VICE?

An **emulator** is a program that makes a modern computer behave like an old one. [VICE](https://vice-emu.sourceforge.io/), the Versatile Commodore Emulator, is the best known free and open source emulator for Commodore computers, including the PET (its PET emulator is called `xpet`). People use it to run old programs without the old hardware, and developers use it to test and debug software. VICE doesn't support MIDI on the PET, and it leaves the PET's second sound voice silent.

## What is PetSynth II?

**PetSynth II MIDI** turns a Commodore PET, one of the first personal computers, into a synthesizer you play from a MIDI keyboard or music software. (MIDI is the standard way electronic instruments talk to each other.) The kit includes a PET Expansion System, a MIDI Expansion Adapter, a clip-on stereo audio adapter, a MIDI Monitor and the PetSynth II software, with no soldering needed. The MIDI comes in through a card in my expansion system, and the sound comes from the PET's VIA 6522 chip, which gives it two voices. You can get it at the Chiron-Studios store: https://www.chiron-studios.com/products/petsynth-ii-midi

## Why this modified VICE exists

In normal VICE, PetSynth II can't get MIDI at all, and only one of its two voices makes sound. I wanted to develop and debug my software on a PC, and to let people who have bought PetSynth II run it on Windows, so I asked Claude (Anthropic's AI) to modify VICE. I gave it my MIDI card and expansion schematics and my PetSynth II source code, and Claude wrote the code that makes VICE behave the way my real hardware and software expect. I specified what was needed, tested every build on Windows, and own the project.

![PetSynth II running in this modified VICE, with the new PET MIDI interface settings (MIDI in/out and the second-voice option)](pet-midi-2ndvoice-screenshot.png)

This is a development and testing tool, not a replacement for a real PET. The sound is much rougher and the delay far longer than on the real hardware. PetSynth II itself isn't included, so you need your own copy.
## What's in this repository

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

## Credits

Built by Chiron Bramberger (Chiron-Studios) together with Claude (Anthropic). Claude wrote the VICE patches in this repository and tested them in a Linux build of the emulator. Chiron specified the hardware (the CSEXI expansion and the MIDI card), tested every build on Windows, and owns the project.

VICE itself is by the [VICE Team](https://vice-emu.sourceforge.io/) and is released under the GNU General Public License. This repository only holds the patches and the build recipe.

## Machine Tools Disclosure

<table>
<tr>
<td width="240" valign="top"><a href="https://github.com/chironb/Machine-Generated-Disclosure-Logos"><img src="https://raw.githubusercontent.com/chironb/Machine-Generated-Disclosure-Logos/main/Machine_Logos_Level5_Machine_Generated_150DPI.png" width="220" alt="HUMAN CRAFTED logo"></a></td>
<td valign="top">

**MACHINE GENERATED**

Where directly experienced content is machine-generated with minimal creative human intentionality and awareness.

This work is based primarily on [PetSynth II](https://www.chiron-studios.com/products/petsynth-ii-midi) and it's associated PET Expansion System and PET MIDI Adapter. 

This disclosure covers the process of having AI do the heavy lifting as I have zero experience with the VICE code-base or with emulation development in general. It is not intended to be a new branch of VICE or something that I would expect the VICE developers to integrate into their code-base. It would be wonderful if this AI coded work could provide them with a reference for supporting my hardware within their own development process. 

In-short: This is a vibe-coded update I needed personally to solve a specific problem which I'm sharing so others can use it if desired. This can serve as a proof-of-concept / prototype / reference-design for the VICE team if they would like to support my hardware in the future. 

This is a tool that I needed to accelerate my PetSynth II development. I basically wanted to be able to plug a MIDI keyboard into my desktop machine and test incremental changes to PetSynth II. 

So yeah bro this is fully vibe-coded. It's a short-term stop-gap kludge so I don't have to drag my big-ass PET out every time I need to test small changes to PetSynth II. 

Also if someone on the VICE team wants to support this please reach to me and I'll supply my PetSynth II software and the PET MIDI Monitor software for testing.

*[What does this logo mean?](https://github.com/chironb/Machine-Generated-Disclosure-Logos)*

</td>
</tr>
</table>

## License

This project follows VICE's license: the GNU General Public License, version 2 or (at your option) any later version. See the [LICENSE](LICENSE) file. The new source files carry the same notice as VICE's own files.

The latest Windows build is on the [Releases page](https://github.com/chironb/vice-petmidi/releases).
