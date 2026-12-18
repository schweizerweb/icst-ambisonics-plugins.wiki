The ICST Ambisonics Plugins provide Encoding and Decoding of the Ambisonics B-Format, as well as several additional tools for spatial audio production.

This Wiki provides a user manual, describing technical backgrounds and all available settings. It covers **version 4.0**.

![Screenshot ICST AmbiPlugins 4.0: Multi-Encoder with four groups and the Animator](Screenshot_AmbiPlugins_4.png)

![Screenshot ICST AmbiDecoder 4.0 with speaker settings in Multi-Decoder mode](Screenshot_Decoder_4.0.0.png)

*ICST AmbiDecoder 4.0 with the speaker settings window in Multi-Decoder mode:*

| # | Element | # | Element |
| - | ------- | - | ------- |
| 1 | Radar, top view (X/Y) | 7 | Multi-Decoder mode on/off |
| 2 | Radar, front view (X/Z) | 8 | Number of decoder units (up to 4) |
| 3 | Settings and help | 9 | Filter curves of all decoder units |
| 4 | Toggle full/half sphere and XYZ/AED | 10 | Decoder units: name, speakers, order, weighting, filter, gain, mute |
| 5 | Settings menu (Speaker, Decoding, Filter, Options) | 11 | Receive OSC from the Encoders (port, timeout) |
| 6 | Speaker list and buttons (add, remove, scaling, test all speakers, up/down) | | |

Find individual pages here:

* [Installation](Installation)
* [ICST AmbiEncoder](ICST-AmbiEncoder)
* [ICST AmbiDecoder](ICST-AmbiDecoder)
* [ICST Animator](ICST-Animator)
* [Radar Interaction](Radar-Interaction)
* [OSC](OSC)
* [Tutorials](Tutorials)

## What's new

### Version 4.0

Version 4.0.0 was released on 9 November 2026 ([download](https://github.com/schweizerweb/icst-ambisonics-plugins/releases/tag/4.0.0)).

* **Animator** (Multi-Encoder): a timeline that moves and transforms source groups in sync with the DAW transport. Scenes can be exported and imported as XML. See [ICST Animator](ICST-Animator).
* **Blauert filter** (Encoder): direction-dependent filtering based on Blauert's directional bands, switchable per source, with the modes *Standard* and *Height Only* and an adjustable intensity.
* **OSC Out** (Encoder): optionally send group positions; each external target sends all sources, all groups, both, or a selection.
* **Groups** (Multi-Encoder): the context menu offers *Reset Stretch*, *Reset Rotation* and *Apply color to sources*.
* **Radar**: toggle between full and half sphere, toggle XYZ/AED display in the point info bar.
* **Decoder filters**: Q value adjustable with the mouse wheel.

### Versions 3.1 and 3.2

* **Multi-Decoder mode** (3.1): up to four decoder units in one plugin, each with its own speaker subset, order, weighting and filters.
* **Decoder filters** (3.1): up to 8 filters per speaker, filter gain in dB.
* **JavaScript** (3.2): new methods `s.getGain`, `s.setGain`, `s.setName` and `s.setGroupName` for OSC In scripts.
* **Speaker test** (3.2): uses pink noise instead of white noise.
* Disabled speakers are skipped in processing.

> [!IMPORTANT]
> The dialog-based animator of earlier versions was removed. Its configurations stored in older projects are no longer read.
