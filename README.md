# Awesome SMK-37

**[Türkçe](README.tr.md)**

Everything around the **M-VAVE SMK-37** keyboards (SMK-37 Pro, SMK-37 Elite, MKE-P37, and the Donner Starrykey 37
Play, which takes the Pro's packages): custom firmwares, installers, backup and recovery, building your own,
documents and the community.

The full, current firmware catalogue with versions and install buttons is
**[The Firmware Hub](https://thefirmwarehub.com/smk37/)**. This list groups the firmwares by what they do and adds
what a catalogue does not hold: the tools, the guides and the source behind them.

Models: **P** Pro · **E** Elite · **M** MKE-P37. As listed by their authors and The Firmware Hub, December 2026;
check each project before you install.

**Before any of it:** [make a full flash backup](#backup-and-recovery). Your unit's calibration and Bluetooth
pairing exist nowhere else.

## Contents

- [Firmwares](#firmwares)
- [Installing and switching](#installing-and-switching)
- [Backup and recovery](#backup-and-recovery)
- [Building your own](#building-your-own)
- [As a MIDI controller](#as-a-midi-controller)
- [Documents and reverse engineering](#documents-and-reverse-engineering)
- [Community](#community)

## Firmwares

### Synths

| Firmware | By | Models | What |
|---|---|---|---|
| [OberVave](https://github.com/zvenson/obervave) | zvenson | P E M | eight-voice analog-style polysynth, four tracks, effects |
| [FMini-1 SMK](https://github.com/ruppert/fmini-1) | Guilherme Ruppert | P E M | a Minimoog model (beta) |
| [P-Vox](https://github.com/HanzVolt/P-Vox) | Hans Volt | E | Polivoks-style synth with a 64-step sequencer |
| [DUELL](https://github.com/oscillr/DUELL) | OSCILL/R | P E M | two synth parts side by side on one screen |
| [Vector37](https://github.com/genkigenki/Vector37) | genkigenki | P E M | overtone synth with orbiting partials and MIDI out |
| [Speak37](https://github.com/genkigenki/Speak37) | genkigenki | P E M | a synth that sings and speaks the notes |
| [YANKI](https://github.com/anilalperoner/yanki-smk37-pro) | Anıl Öner | P | mono synth with a runaway space delay and 16 machine effects |
| [winampFM Synth](https://github.com/genkigenki/winampFM/tree/smk37) | Hericdk, port genkigenki | P E M | a synth groovebox dressed as Winamp 2 |

### Grooveboxes, drums and samplers

| Firmware | By | Models | What |
|---|---|---|---|
| [Felucca SMK](https://github.com/ChanceTheMaker/felucca-smk) | Chance Roth | P E | synth and step sequencer, with a simulator and an editor |
| [Skiff](https://github.com/illuminus5/skiff) | illuminus5 | P E M | six-track synth and drum groovebox (needs V016); a Starrykey package too |
| [Snoop37](https://github.com/genkigenki/sloop-fm1/tree/snoop37) | isod89 (SLOOP), port genkigenki | P E M | the SLOOP groovebox with pad colours and drums |
| [Mewcoder](https://github.com/MiloMeowzers/mewcoder-smk37) | MiloMeowzers | E | SLOOP-based groovebox with vocoder and harmoniser builds |
| [OpenVALive](https://github.com/Tom-Rfid/OpenVALive_SMK-37) | Tom-Rfid | P E | four-track live-looping groovebox with pressure on the pads |
| [ORBIT](https://github.com/genkigenki/orbit/tree/smk37) | dspaudio, port genkigenki | P E M | four-track groovebox with OP-1-like screens |
| [Melodee](https://github.com/genkigenki/melodee/tree/smk37) | keremimo, port genkigenki | P | groovebox across keys, pads and faders |
| [FOMAJAM](https://github.com/konsumer/fomajam) | konsumer | P E M | nine-track drum machine and sampler |
| [X0X](https://github.com/genkigenki/fm1-x0x/tree/smk37) | Charles Vestal, port genkigenki | P E M | 909, 808, two 303s and a break player |
| [CHOPPAH](https://github.com/anilalperoner/choppah-smk37-pro) | profikid, port Anıl Öner | P | Amen-break chopper with performance pads (beta) |
| [Ketch](https://github.com/genkigenki/fm1-tracker-ketch/tree/smk37) | risseraka, port genkigenki | P E M | a tracker: songs, chains, phrases, instruments |

### Generative and ambient

| Firmware | By | Models | What |
|---|---|---|---|
| [AMB-1](https://github.com/genkigenki/fm1-amb/tree/smk37) | Charles Vestal, port genkigenki | P E M | ambient machine after Music for Airports |
| [DUB-1](https://github.com/genkigenki/fm1-dub/tree/smk37) | sbegueria, port genkigenki | P E M | generative dub techno |
| [ZEN-1](https://github.com/genkigenki/zen-1/tree/smk37) | aceyprime, port genkigenki | P E M | generative Japanese ambient scenes |
| [MAKU](https://github.com/genkigenki/MAKU37) | okumurari, port genkigenki | P E M | ambience that never stops |
| [Makkuro37](https://github.com/genkigenki/Makkuro37) | genkigenki | P E M | eight microtonal drones |
| [AISLING](https://github.com/stephencummins/smk37-aisling) | Stephen Cummins | E | generative Irish ambient instrument |
| [FRASIL](https://github.com/styvesgoupil/frasil) | Styves Goupil | E (P M untested) | drones, chords and reverb |

### Keys and organs

| Firmware | By | Models | What |
|---|---|---|---|
| [Erik37](https://github.com/genkigenki/erik37) | genkigenki | P E M | sampled concert grand |
| [Frodhes](https://github.com/leonardoMirabal/frodhes) | Leonardo Mirabal | P E M | physically modelled electric piano |
| [FMEL-1](https://github.com/genkigenki/fmel-1/tree/smk37) | Antonio Altea, port genkigenki | P E M | Mellotron-style tape sounds |
| [B3 ORGAN](https://github.com/R-Jeb/setBfree-fm1) | R-Jeb | E (P M emulated) | tonewheel organ on setBfree |
| [OrGigs](https://github.com/orgelbobo/orgigs) | Bobo | E | organ with many tone generators and models |

### Chords, play and learning

| Firmware | By | Models | What |
|---|---|---|---|
| [ChoralRoot](https://github.com/genkigenki/ChoralRootFM1/tree/smk37) | Quixotic7, port genkigenki | P E M | chord instrument in the Orchid's manner |
| [FoMni](https://github.com/genkigenki/fm1-fomni/tree/smk37) | Charles Vestal, port genkigenki | P E M | Omnichord-style chord harp |
| [Polly](https://github.com/genkigenki/fm1-polly/tree/smk37) | Charles Vestal, port genkigenki | P E M | pocket arranger with General MIDI sounds |
| [GHOULBOX](https://github.com/genkigenki/Felucca/tree/ghoulbox-smk37) | Jason Persinger, port genkigenki | P E M | dungeon synth: drones and a hurdy-gurdy crank |
| [Rainbow Mode](https://github.com/genkigenki/RAINBOW37) | joshbartlettband-web, port genkigenki | P E M | a music toy for children, colour-coded pads |
| [Mini Maestro](https://github.com/Silveran/mini-maestro) | Silveran | E | piano tutor |

### From M-VAVE

| | |
|---|---|
| Stock firmware (V016 and earlier) | M-VAVE's own; the history and notes are kept in [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs). Most custom firmwares start from V016. |
| [SMK37 OPEN](https://github.com/m-vave/smk37_open) | M-VAVE's official open firmware for the Pro and Elite (GPL-3.0 app on a binary SDK), with a [browser workbench](https://open.m-vave.com/smk37-workbench): eight tracks, DX7 / 303 / 808 engines, Bluetooth audio |

## Installing and switching

- [genkigenki's SMK-37 installer](https://genkigenki.github.io/smk37/): one browser page for most ports and genkigenki's own firmwares.
- Each project's own installer, linked from its README or its [Firmware Hub](https://thefirmwarehub.com/smk37/) card.
- `fm1_install.py`: the command-line installer of [fm1-base](https://github.com/charlesvestal/fm1-base) and Felucca;
  the SMK-37 layer makes it take the stock V016 package and SMK port names.
- [smk37-switch](https://github.com/anilalperoner/smk37-switch): move between firmwares from one folder of packages:
  SHA-256 checked, from-and-to shown, through V016 between two custom firmwares.
- [The Firmware Hub Web Player](https://play.thefirmwarehub.com/): try firmwares in the browser before installing.

## Backup and recovery

- [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup): the full 1 MiB flash backup in one
  command (Linux), nothing written, and a script that checks any copy later.
- [fm1-to-smk37 docs/02](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/02-update-and-recovery.md): the
  update protocol, the backup methods, recovery from mild to severe, the way back to stock.
- [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool): reads and writes the chip's flash in its boot mode.
- [The Firmware Hub knowledge base](https://thefirmwarehub.com/kb/): install, rescue and play notes.
- USB_KEY dongles for a keyboard that answers nothing, built for the FM-1 (same chip; untried on the SMK):
  [FM-1 Transporter](https://github.com/kurogedelic/FM-1-transporter),
  [MvaveFM1Unbricker](https://github.com/Quixotic7/MvaveFM1Unbricker).

## Building your own

- [fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37): the port kit: hardware, flash map, update and
  recovery, porting SLOOP and Felucca forks, controls mapping, pitfalls.
- [smk37-porting-guide](https://github.com/anilalperoner/smk37-porting-guide): porting an fm1-base app, step by step
  (EN / TR).
- [hello-smk37](https://github.com/anilalperoner/hello-smk37): a starter app on fm1-base that reads every control.
- [smk37-dsp-lab](https://github.com/anilalperoner/smk37-dsp-lab): try a sound on the computer first: YANKI's engine
  played from a text score to WAV.
- [fm1-base](https://github.com/charlesvestal/fm1-base) and [felucca-bsp](https://github.com/hugelton/felucca-bsp):
  the platform and the board support most new firmwares are built on.
- [Felucca](https://github.com/hugelton/Felucca) ([SMK branch](https://github.com/genkigenki/Felucca/tree/smk37))
  and [SLOOP](https://github.com/isod89/sloop-fm1) ([SMK branch](https://github.com/genkigenki/sloop-fm1/tree/smk37)):
  the two families most ports come from.
- [SMK37 OPEN source and SDK](https://github.com/m-vave/smk37_open): M-VAVE's own development kit.
- [The Firmware Hub tools](https://thefirmwarehub.com/tools/) and [submission rules](https://thefirmwarehub.com/submit/).

## As a MIDI controller

- [smk37-midi-map](https://github.com/anilalperoner/smk37-midi-map): what each control sends on the stock firmware,
  measured, with a capture tool for your own setup.
- [fl-studio-smk37](https://github.com/anilalperoner/fl-studio-smk37): an FL Studio controller script built from that
  map.

## Documents and reverse engineering

- [smk37-faq](https://github.com/anilalperoner/smk37-faq): questions and answers and troubleshooting for the stock
  keyboard: USB, Bluetooth, DAW setup, the synth, the sequencer, updates (EN / TR), each answer with its source.
- [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs): hardware notes, the user manual, DX7 SysEx
  banks, the stock firmware history.
- [smk37-firmware-custom-mod](https://github.com/amalahama/smk37-firmware-custom-mod): a patch on the stock V016
  (a Bluetooth MIDI fix) and notes on the firmware's structure.
- [jielie](https://github.com/kagaimiq/jielie) and [jl-misctools](https://github.com/kagaimiq/jl-misctools): JieLi
  chips, the `.fwsc` container, unpacking tools.
- [FM-1-RE](https://github.com/AL-255/FM-1-RE): reverse engineering of the FM-1, the SMK-37's sibling.

## Community

- [Elektronauts: the SMK-37 Pro thread](https://www.elektronauts.com/t/m-vave-smk-37-pro-affordable-dx7-emulator/234750)
- [M-VAVE forum](https://forum.m-vave.com)
- [The Firmware Hub](https://thefirmwarehub.com/)

## Contributing

Missing something, or a link moved? Open an issue or a pull request: the name, the author, the models it runs on,
one line on what it is, and the link to its source. Firmwares need public source; nothing that ships M-VAVE's own
files or anyone's flash dump.

Unofficial; not affiliated with M-VAVE. Licence of this list: [CC0-1.0](LICENSE).
