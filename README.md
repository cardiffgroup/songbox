# Songbox — a cassette that writes you a song

*fabPlane Retro Board Jam, December 2026. Board version 1.01.05.*

![hero](images/hero.png)

Hold **REC**, say what you want ("a ballad about waiting up for someone to come home"), let go. The reels spin while it thinks,
then it sings you an original song: words, tune and voice, made on the board itself. No Wi-Fi, no account, no cloud.
Play it on the built-in speaker or send it to any Bluetooth speaker or headphones.

As far as we know, this is the world's first offline music generation toy.

The retro part is a 90s tape recorder: the whole board is a cassette (100 x 63.5 mm, label strip "A / 60", two reels, deck keys
along the bottom). The twist is that the tape writes its own songs.

## Hear it

Ten songs the board's brain chip wrote and sang, start to finish, each from one request. Each runs two and a half to three minutes.
The light show is the reels playing along to that song.

| Style | The request | First sound | Song | Light show |
|---|---|---|---|---|
| Rock | A rock song about chasing a crazy dream | 4 min 57 s | [rock.mp3](songs/rock.mp3) | [rock.mp4](shows/rock.mp4) |
| Ballad | A ballad about waiting up for someone to come home | 4 min 13 s | [ballad.mp3](songs/ballad.mp3) | [ballad.mp4](shows/ballad.mp4) |
| Country | A country western song about an old truck that still runs | 4 min 5 s | [country.mp3](songs/country.mp3) | [country.mp4](shows/country.mp4) |
| Reggae | A reggae song about a slow Sunday morning | 4 min 1 s | [reggae.mp3](songs/reggae.mp3) | [reggae.mp4](shows/reggae.mp4) |
| Hip hop | A hip hop song about building something from nothing | 7 min 32 s | [hip-hop.mp3](songs/hip-hop.mp3) | [hip-hop.mp4](shows/hip-hop.mp4) |
| Folk | A cheerful singer-songwriter folk song in the style of Raffi, like Baby Beluga, about a little otter in the sea | 3 min 54 s | [folk.mp3](songs/folk.mp3) | [folk.mp4](shows/folk.mp4) |
| Rap | A rap song about cruising through the city at night | 4 min 38 s | [rap.mp3](songs/rap.mp3) | [rap.mp4](shows/rap.mp4) |
| Punk | A punk song about skipping work and going to the beach | 4 min 46 s | [punk.mp3](songs/punk.mp3) | [punk.mp4](shows/punk.mp4) |
| Pop | A Spice Girls, boy band style pop song about the first day of summer | 5 min 22 s | [pop.mp3](songs/pop.mp3) | [pop.mp4](shows/pop.mp4) |
| Soul | A Motown soul song about dancing in the kitchen with someone you love | 6 min 35 s | [soul.mp3](songs/soul.mp3) | [soul.mp4](shows/soul.mp4) |

## What's on the board

| Block | Part | Job |
|---|---|---|
| Brain | Rockchip RV1126B-P (4 cores + NPU) | runs Linux and the song-making software from the microSD card |
| Memory | 2 x 1 GB DDR3 (2 GB) | routed copy of Rockchip's own simulated DDR3 template |
| Power + sound | Rockchip RK809-2 | all the supply rails, microphone input, speaker driver, headphone outputs |
| Microphone | on-board MEMS mic (bottom port) | hears through a pinhole in the cassette face under VOL − |
| Bluetooth | JieLi AC6955F4 | takes the sound from the RK809 and sends it to a Bluetooth speaker or headphones; the brain tells it what to pair with over a UART |
| Battery | USB-C charging (TP4056), 4000 mAh pouch on a 2-pin plug | slide switch drives a P-MOSFET, so the switch never carries the load |
| Lights | 24 WS2812B-2020 RGB LEDs, 12 around each reel, own 5 V supply | spin while it writes, dance to the music (left reel = left channel) |
| Keys | REC, PLAY, PREV, NEXT, STOP, VOL +/−, LIGHTS | deck-style; hold PLAY for 3 seconds to pair a Bluetooth speaker; LIGHTS turns the show off (red still shows while you record) |
| Storage | microSD on the back | songs and the operating system |

Block diagram:

```
 mic ──► RK809 (power + sound) ──► speaker
            │  ▲         │
            │  │ I2S     └──► line-in ──► JieLi AC6955F4 ──► Bluetooth speaker / headphones
            ▼  │                              ▲ UART
 USB-C ─► charger ─► battery ─► switch ─► RV1126B-P brain ◄──► 2 GB DDR3
                                           │       │
                                     microSD    keys, 24 reel LEDs (5 V boost)
```

## How it works for the person holding it

![how it works](images/how-it-works.png)

The lights have a small colour language: gold = normal, red = recording or needs attention, blue = Bluetooth. While a song plays, the reels use every colour.

While it writes your song, both reels glow gold and a red light runs round each one:

![writing a song](images/thinking.gif)

The back side is where the battery, the speaker and the memory card plug in:

![the back side](images/back-side.png)

## Files

| Folder | What |
|---|---|
| `kicad/` | the board (`.kicad_pcb`, `.kicad_pro`), the schematic, and the project's footprint and 3D-model libraries |
| `fab/` | gerbers + drill, the stack-up table, and the parts list and placement file in PCBWay's layout (`BOM-PCBWay.csv`, `centroid-PCBWay.csv`) and in JLCPCB's (`BOM.csv`, `CPL.csv`) |
| `docs/` | the schematic as a PDF |
| `images/` | renders |
| `songs/` | ten songs made on the board's brain chip |
| `shows/` | the reel light show for each song |

## Build instructions

1. Order the board assembled from the files in `fab/`, with the settings under "Ordering at PCBWay" below.
2. On the back, plug the battery and the speaker into their 2-pin plugs and push in the microSD card.
3. Slide the switch on.

The board:

- 6 layers, 1.6 mm, 1 oz copper on every layer, ENIG. Top to bottom: parts and signals, ground, signals, ground, power, parts and signals.
- **Stack-up:** one 1080 prepreg sheet (0.08 mm) under each outer layer. It matches the dielectric of the Rockchip memory template
  (50 Ω at 4.5 mil). The same table is in `fab/STACKUP.md` and inside the board file.

  | Layer | Carries | Material | Thickness (mm) | Dk |
  |---|---|---|---|---|
  |  | solder mask |  | 0.018 | 3.8 |
  | F.Cu | parts + signals | 1 oz copper | 0.035 |  |
  |  | prepreg | 1080 x1 (RC68%) | 0.08 | 4.2 |
  | In1.Cu | ground plane | 1 oz copper | 0.035 |  |
  |  | core | FR-4 core | 0.43 | 4.6 |
  | In2.Cu | signals + ground fill | 1 oz copper | 0.035 |  |
  |  | prepreg | 7628 x2 | 0.33 | 4.74 |
  | In3.Cu | ground plane | 1 oz copper | 0.035 |  |
  |  | core | FR-4 core | 0.43 | 4.6 |
  | In4.Cu | power planes | 1 oz copper | 0.035 |  |
  |  | prepreg | 1080 x1 (RC68%) | 0.08 | 4.2 |
  | B.Cu | parts + signals | 1 oz copper | 0.035 |  |
  |  | solder mask |  | 0.018 | 3.8 |
  | | | **Total** | **1.60** | |

- Smallest features: 0.1 mm tracks and gaps. The smallest via is a 0.4 mm pad with a 0.2 mm hole, and no hole on the board is
  under 0.2 mm. Every drilled hole is at least 0.2 mm from other copper. No HDI process, no small-hole option and no via filling needed.
- Parts on both sides; all have LCSC part numbers and maker part numbers. The DDR3 and the brain are BGAs, so order assembled.
- Design check: KiCad DRC 0 errors, 0 unconnected, with the project's rules set to PCBWay's 6-layer minimums and a 0.2 mm
  minimum hole. The schematic is generated from the board and checked pin by pin against it (234 of 234 nets identical),
  KiCad ERC 0 errors.
- Outside the board: a battery and a speaker, each on a 2-pin JST SH plug, and a microSD card.

### Ordering at PCBWay

A fab's instant quote for a few assembled prototypes comes out far higher than the device costs to build. We have sourced it
for significantly less: **under $30 per device**.

- **Files are ready for PCBWay as they are.** `fab/BOM-PCBWay.csv` has one line per part, with the maker's part number and the
  LCSC number. `fab/centroid-PCBWay.csv` has every placement.
- **Order settings:** 6 layers, 1.6 mm, 1 oz inner and outer copper, minimum track and spacing 4/4 mil, minimum hole 0.2 mm, ENIG,
  green mask, white silkscreen, vias covered by the solder mask, no via filling, custom stack-up as in
  `fab/STACKUP.md`, assembly on both sides.
- **JLCPCB:** `fab/BOM.csv` and `fab/CPL.csv` are in JLCPCB's layout, with the angles already corrected to its library footprints.

## What is proven

- **The song software runs on this chip.** The board's brain, the Rockchip RV1126B, on a development board, writes and sings a
  whole song from a request. The ten songs in `songs/` were made that way; the table above gives each one's time to first sound.
- **The request can be spoken.** The same chip turned a recorded spoken request into text and made the ballad in `songs/` from it.
- **The board files pass.** Design check 0 errors, the schematic matches the board net for net, every part has an LCSC number and a
  checked placement, and the board meets PCBWay's published 6-layer design rules.

## Cost

Sourced for significantly less than a fab's instant quote: **under $30 per device**.

## Built with AI

Songbox was designed by Drew of The Cardiff Group with Claude (Anthropic) as the engineer at the keyboard: parts research, the schematic
and pin plan, placement, routing every layer (with an open-source autorouter plus guarded scripts that keep a change only if the
design check improves and the memory routing stays where Rockchip's template put it), the art, the renders, and this README.
Every decision about what the device is came from Drew.

## Licence

The board, its schematic, the parts and placement files, the art, the renders and these documents are released under the
**CERN Open Hardware Licence Version 2, Strongly Reciprocal (CERN-OHL-S-2.0)**. Full text: `LICENSE`.
Anyone may make, change and sell the device. Anyone who ships a changed version must also share its design files under this
same licence.

SPDX-License-Identifier: CERN-OHL-S-2.0

Each third-party piece below keeps its own licence and is not relicensed by this one:

Rockchip's DDR3 layout template, the AC6955F symbol from kagaimiq/jielie, KiCad's standard libraries.
