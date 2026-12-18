The ICST Ambisonics Plugins provide Encoding and Decoding of the Ambisonics B-Format, as well as several additional tools for spatial audio production.

This Wiki provides a user manual, describing technical backgrounds and all available settings. It covers **version 4.0**.

![ICST AmbiPlugins 4.0: Multi-Encoder, Animator, Decoder and speaker filters](Screenshot_AmbiPlugins_4.0_Collage.png)

## Pages

| Page | Content |
| ---- | ------- |
| [Installation](Installation) | Download, plugin formats, installers, REAPER templates |
| [ICST AmbiEncoder](ICST-AmbiEncoder) | Mono- and Multi-Encoder, settings, distance encoding, Blauert filter, air absorption |
| [ICST AmbiDecoder](ICST-AmbiDecoder) | Speaker setup, filters, Multi-Decoder mode, presets |
| [ICST Animator](ICST-Animator) | Timeline for group movements (new in 4.0) |
| [Radar Interaction](Radar-Interaction) | Mouse and keyboard control of the radar |
| [OSC](OSC) | OSC messages for receiving and sending |
| [Tutorials](Tutorials) | Videos and OSC snippets |

## What's new

### Version 4.0

Version 4.0.0 was released on 9 November 2026 ([download](https://github.com/schweizerweb/icst-ambisonics-plugins/releases/tag/4.0.0)).

* **Animator** (Multi-Encoder): a timeline that moves and transforms source groups in sync with the DAW transport. Scenes can be exported and imported as XML. See [ICST Animator](ICST-Animator).
* **Blauert filter** (Encoder): direction-dependent filtering based on Blauert's directional bands, switchable per source, with the modes *Standard* and *Height Only* and an adjustable intensity. See [Blauert Filter](ICST-AmbiEncoder#blauert-filter).
* **OSC Out** (Encoder): optionally send group positions; each external target sends all sources, all groups, both, or a selection. See [OSC Out](ICST-AmbiEncoder#osc-out).
* **Groups** (Multi-Encoder): the context menu offers *Reset Stretch*, *Reset Rotation* and *Apply color to sources*.
* **Radar**: toggle between full and half sphere, toggle XYZ/AED display in the point info line.
* **Decoder filters**: Q value adjustable with the mouse wheel.

### Versions 3.1 and 3.2

* **Multi-Decoder mode** (3.1): up to four decoder units in one plugin, each with its own speaker subset, order, weighting and filters. See [Multi-Decoder mode](ICST-AmbiDecoder#multi-decoder-mode).
* **Decoder filters** (3.1): up to 8 filters per speaker, filter gain in dB.
* **JavaScript** (3.2): new methods `s.getGain`, `s.setGain`, `s.setName` and `s.setGroupName` for OSC In scripts.
* **Speaker test** (3.2): uses pink noise instead of white noise.
* Disabled speakers are skipped in processing.

> [!IMPORTANT]
> The dialog-based animator of earlier versions was removed. Its configurations stored in older projects are no longer read.
