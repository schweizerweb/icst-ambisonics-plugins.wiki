<h1 align="center">ICST Ambisonics Plugins</h1>

<p align="center"><b>Ambisonics encoding and decoding for spatial audio production</b><br>
User manual for version 4.0 · developed at <a href="https://www.zhdk.ch/forschung/icst">ZHdK ICST</a></p>

<p align="center">
<a href="https://github.com/schweizerweb/icst-ambisonics-plugins/releases/latest"><img src="https://img.shields.io/github/v/release/schweizerweb/icst-ambisonics-plugins?label=release&color=e43434" alt="Latest release"></a>
<img src="https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20Linux-555" alt="macOS, Windows, Linux">
<img src="https://img.shields.io/badge/VST3%20%7C%20AU%20%7C%20LV2-555" alt="VST3, AU, LV2">
<a href="https://github.com/schweizerweb/icst-ambisonics-plugins/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-555" alt="GPL-3.0"></a>
</p>

<p align="center"><b><a href="https://github.com/schweizerweb/icst-ambisonics-plugins/releases/latest">Download</a></b> · <a href="Installation">Installation</a> · <a href="ICST-Animator">Animator</a> · <a href="#whats-new">What's new</a></p>

The ICST Ambisonics Plugins encode and decode the Ambisonics B-format and offer several additional tools for spatial audio production. This wiki is the user manual: it describes the technical background and all available settings.

> [!TIP]
> **New to the ICST AmbiPlugins?** The online guide on ambisonics.ch explains the signal flow and the first steps in REAPER: [Overview](https://ambisonics.ch/icst-ambisonics-plugins/01_overview/) → [How it Works](https://ambisonics.ch/icst-ambisonics-plugins/03_how_it_works/) → [Quick Start](https://ambisonics.ch/icst-ambisonics-plugins/04_quick_start/)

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
| [Glossary](Glossary) | Short explanations of the terms used in this wiki |
| [Tutorials](Tutorials) | Video tutorials ([YouTube](https://www.youtube.com/@ZHDK_ICST/videos)), [online guide](https://ambisonics.ch/icst-ambisonics-plugins/01_overview/) and OSC snippets |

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
