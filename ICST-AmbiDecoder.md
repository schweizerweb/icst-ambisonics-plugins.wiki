> See also in the online guide: [ICST Decoder](https://ambisonics.ch/icst-ambisonics-plugins/08_icst_decoder/) · [ICST MultiDecoder](https://ambisonics.ch/icst-ambisonics-plugins/09_icst_multidecoder/)

![ICST AmbiDecoder 4.0 with speaker settings](Screenshot_Decoder_4.0.0.png)

| # | Element | # | Element |
| - | ------- | - | ------- |
| 1 | Radar, top view (X/Y) | 7 | Multi-Decoder mode on/off |
| 2 | Radar, front view (X/Z) | 8 | Number of decoder units (up to 4) |
| 3 | Settings and help | 9 | Filter curves of all decoder units |
| 4 | Toggle full/half sphere and XYZ/AED | 10 | Decoder units: name, speakers, order, weighting, filter, gain, mute |
| 5 | Settings menu (Speaker, Decoding, Filter, Options) | 11 | Receive OSC from the Encoders (port, timeout) |
| 6 | Speaker list and buttons (add, remove, scaling, test all speakers, up/down) | | |

## General

Since version 3.0, the ICST Ambisonics Plugins have a variable ambisonics order. The order is set in the settings window, so it can be changed without recreating the spatial information.

### Input

The number of input signals equals the number of ambisonics channels of the chosen order, i.e. (order + 1)².

Requirements:

* ACN channel order [Ambisonic Channels](https://ambisonics.ch/ambisonics-101/#4-what-is-b-format)
* SN3D normalization

Note: Angles follow the navigation convention (azimuth clockwise). The cartesian coordinates follow the AmbiX convention: Right = +X, Front = +Y, Top = +Z.

### Output

The number of processed output channels corresponds to the number of defined speakers in the plugin. A maximum of 64 channels is supported.

## Settings <img src=settings.png height=30>

A click on the settings button opens the always-on-top window *Speaker settings* with all plugin settings. Its sections are described below.

### Menu

Presets and other functions are accessed through the menu bar at the top of the settings window:

| Menu | Items |
| ---- | ----- |
| Speaker | **Edit mode** (toggles between edit mode and presentation mode, see [below](#edit-mode-and-presentation-mode)), **Save preset**, **Load preset**, **Manage presets...**, **Import/Export** (e.g. CSV) |
| Decoding | **Save preset**, **Load preset**, **Manage preset...** for the decoding settings (order, weighting, Multi-Decoder units) |
| Filter | **Manage preset...** for speaker filter presets |
| Options | **Backup all presets** (stores all preset files in a ZIP file), **Restore all presets** (from such a ZIP file) |
| ? | **About...** |

#### Edit mode and presentation mode

<img src="Screenshot_Decoder_4.0.0_Presentation_Mode.png" width=700>

**Speaker → Edit mode** (1) switches the radar between two modes:

| Mode | Radar shows |
| ---- | ----------- |
| Edit mode on | The speakers; their positions can be edited in the radar and in the speaker list |
| Edit mode off (presentation mode) | All incoming sources of all active Encoders (2), Mono- and Multi-Encoders, with their names, in real time. The speakers are not shown. |

For the presentation mode, **Receive OSC messages** must be enabled in the [OSC](#osc) section of the Decoder, and the Encoders must send their positions to the Decoder ([OSC Out → Internal](ICST-AmbiEncoder#internal)), with the same port.

#### Preset Manager

**Manage presets...** opens the Preset Manager. It lists all presets of this type with their creation date.

<img src="Screenshot_Decoder_4.0.0_Preset_Manager.png" width=600>

| Control | Description |
| ------- | ----------- |
| Apply | Loads the preset of this row |
| Remove | Deletes the selected presets (several rows can be selected) |
| Remove All | Deletes all presets of this type |
| Restore Defaults | Restores the presets shipped with the plugin; user changes to these presets are overwritten (with confirmation) |
| Import | Imports preset files (XML). Files can also be dropped onto the window. |
| Export | Exports the selected presets to a folder |
| Export All | Exports all presets of this type to a folder |

The Encoder uses the same Preset Manager (button **manage...** in the settings).

### Speakers

#### Speaker list

| Columns | Description |
| ------- | ----------- |
| CH | Channel index |
| Name | Speaker name (display) |
| X, Y, Z | Cartesian speaker coordinates in meters |
| A, E | Polar speaker coordinates: azimuth and elevation in degrees |
| D [m] | Distance from the center of the room in meters |
| Delay [ms] | Total sound delay from speaker to center |
| Delay comp. [ms] | Automatic delay compensation for the speaker position in milliseconds |
| Color | Color of the speaker in the radar view |
| M & S | Mute and solo for each speaker |
| Gain [dB] | An individual gain for each speaker can be applied |
| Test | Speaker test: pink noise on this channel |
| Filter | Checkbox to enable/disable the filter of this speaker. The filter curve is displayed as thumbnail. A click on the thumbnail opens the detailed filter setting dialog |

#### Buttons

| Button | Description |
| ------ | ----------- |
| add / remove | Add or remove speakers |
| scaling | Proportionally stretches/shrinks the existing speaker placements in all 3 dimensions (X/Y/Z) |
| test all speakers | Sends a pink noise signal to the speakers, one after the other |
| up / down | Move the selected speaker in the list |

Right-click (or Ctrl-click) on a selection of several speakers opens a context menu:

* **Apply Color from CH n**, **Apply Filter from CH n**, **Apply Gain from CH n**: copy the value of the clicked speaker to all selected speakers
* **Gain -0.5 dB** / **Gain +0.5 dB**: change the gain of all selected speakers

#### Filters

Each speaker has a filter bank of up to 8 filters.

Click on the filter curve in the column *Filter* of the speaker list to open the filter window:

![Decoder_Filter](Screenshot_Decoder_4.0.0_Filter.png)

| Parameter | Description |
| --------- | ----------- |
| Type | Filter types: <ul><li>Off</li><li>Low-Pass</li><li>Band-Pass</li><li>High-Pass</li><li>Low-Pass (O1), 1st order</li><li>High-Pass (O1), 1st order</li><li>Notch</li><li>Low Shelf</li><li>High Shelf</li><li>Peak</li></ul> |
| Frequency [Hz] | Cut-off or center frequency of the filter |
| Q value | Used for all filters, except 1st order low/high pass. Can also be changed with the mouse wheel. |
| Gain [dB] | Used for notch, peak, low/high shelf filters |
| Graph | The filter curve is pre-calculated and displayed in the graph. Filters can also be edited by dragging their handles in the graph. |
| Bypass filter | Bypasses the whole filter bank of this speaker |
| FFT | Shows the spectrum of this speaker's signal in the graph; the display level can be adjusted with *Scaler [dB]* |
| Presets | Settings can be loaded from presets, or saved to a new preset |

### Ambisonics

<img src="Screenshot_Decoder_4.0.0_Ambisonics.png" width=700>

*Ambisonics and OSC sections of the speaker settings window, with Multi-Decoder mode off and channel weights set to Manual.*

With **Multi-Decoder mode** off, one decoder is used for all speakers. **Ambisonics order** sets the decoding order, **Channel weights** the weighting of the ambisonics channels. With Multi-Decoder mode on, these settings are made per decoder unit, see [Multi-Decoder mode](#multi-decoder-mode).

The following channel weightings can be selected:

| Method | Description |
| ------ | ----------- |
| In-phase | The weighting of the ambisonics channels depends on their order ([paper](https://www.zhdk.ch/file/live/6b/6b596cd1d45e8b5caad2242a2971f5bda279cf8e/2007_neukom_aes_ambipanning.pdf)) |
| Max-rE | Similar, with a slightly different algorithm |
| Basic | Sets all weights to 1 |
| Manual | The weights of each order (m = 0 … order) can be changed individually with the sliders |

### Multi-Decoder mode

Since version 3.1, the Decoder can run up to four decoder units in parallel. All units receive the same B-format input, but each unit addresses its own subset of speakers and has its own settings. This allows, for example, decoding the top, middle and bottom layer of a loudspeaker array differently.

![Decoder_MultiDecoder](Screenshot_Decoder_4.0.0_MultiDecoder.png)

| # | Control | Description |
| - | ------- | ----------- |
| 1 | Multi-Decoder mode | Activates/deactivates Multi-Decoder mode |
| 2 | # Decoders | Number of decoder units (up to 4) |
| 3 | Unit controls | Per unit: name, speaker subset (*n speakers*), ambisonics order, channel weighting, filter on/off with curve thumbnail, gain knob [dB] and mute (M) |
| 4 | Filter graph | Shows the filter curves of all units in their unit colors |

Recommended procedure: first verify speaker order and levels for each unit, then compare order, weighting and filters.

### OSC

The OSC section is at the bottom of the speaker settings window (see image in [Ambisonics](#ambisonics)). The Encoders send their source positions to this port, see [OSC Out](ICST-AmbiEncoder#internal).

| Setting | Description |
| ------- | ----------- |
| Receive OSC messages | Enables/disables OSC receiving |
| OSC-Port | Port for receiving the positions from the AmbiEncoders (default: 50000) |
| Timeout [ms] | Timeout between two OSC messages (default: 1000 ms). A source disappears if no updated position is received within this time. |
