Short explanations of the terms used in this wiki. For a general introduction to Ambisonics, see [Ambisonics 101](https://ambisonics.ch/ambisonics-101/) on ambisonics.ch.

## Ambisonics basics

| Term | Explanation |
| ---- | ----------- |
| Ambisonics | Technique for recording, producing and reproducing a full-sphere sound field. The sound field is stored independently of the loudspeaker layout and decoded for a specific layout only at playback. |
| HOA | Higher Order Ambisonics: Ambisonics with an order higher than 1, giving a sharper spatial resolution. |
| B-format | The format of an encoded Ambisonics signal: a set of channels (spherical harmonics) that together describe the sound field. |
| Order | Spatial resolution of the B-format. Order *N* needs **(N + 1)²** channels: 1st order = 4, 3rd order = 16, 7th order = 64 channels. The ICST AmbiPlugins support up to 7th order. See [Installation](Installation#plugins). |
| Channel (spherical harmonic) | One component of the B-format. Channel **W** (order 0) is the omnidirectional part; the higher channels carry the directional information. |
| ACN | Ambisonic Channel Number: the channel order used by the plugins (W, Y, Z, X, …). See [ACN channel order](https://ambisonics.ch/ambisonics-101/#4-what-is-b-format). |
| SN3D | Schmidt semi-normalized: the normalization of the channel levels used by the plugins. |
| AmbiX | Common convention combining ACN channel order and SN3D normalization. The plugins also use its coordinate system: Right = +X, Front = +Y, Top = +Z. |
| Encoding | Converting a source signal with a position into B-format. See [ICST AmbiEncoder](ICST-AmbiEncoder). |
| Decoding | Converting the B-format into loudspeaker signals for a given speaker layout. See [ICST AmbiDecoder](ICST-AmbiDecoder). |
| Binaural | Playback over headphones, decoded with head-related transfer functions. Not part of the ICST AmbiPlugins; a separate binaural decoder is used. |

## Positions and coordinates

| Term | Explanation |
| ---- | ----------- |
| XYZ | Cartesian coordinates (see AmbiX above). |
| AED | Polar coordinates: **A**zimuth, **E**levation, **D**istance. Azimuth follows the navigation convention (clockwise, 0° = front). |
| Distance Scaler | Maximum value of the X/Y/Z coordinates. Converts the automation range −1 … +1 into real coordinates; *Infinite* maps an unlimited space into this range. See [Sources](ICST-AmbiEncoder#sources). |
| Unit circle | Circle around the center (radius *Unit Circle Radius*) that separates the inside and outside part of the distance encoding curves. |
| Radar | The top view (X/Y) and front view (X/Z) in the plugin window. See [Radar Interaction](Radar-Interaction). |
| Point info line | Line below the radar with channel, name and position of the selected point. |
| Group / group point | Multi-Encoder only: several sources combined around a group point (star symbol). Moving the group point moves all its sources. |
| Stretch | Factor that scales the distances of the sources from their group point. |
| Rotation quaternion | Mathematical representation of the rotation of a group (four numbers). |

## Encoder

| Term | Explanation |
| ---- | ----------- |
| Mono-Encoder / Multi-Encoder | Plugin for one source (*AmbiEncoder*) or up to 64 sources and 8 groups (*AmbiEncoder_64*). See [Mono-Encoder](ICST-AmbiEncoder#mono-encoder). |
| Distance encoding | Attenuation and filtering of a source depending on its distance from the center. Modes: Standard, Advanced, Exponential, Inverse Proportional. See [Distance Encoding](ICST-AmbiEncoder#distance-encoding). |
| Doppler effect | Pitch change of a moving source, caused by the changing distance. |
| Air absorption | Low-pass filtering that increases with distance. See [Air Absorption](ICST-AmbiEncoder#air-absorption). |
| Blauert filter | Direction-dependent filter based on the directional bands described by Jens Blauert; supports front/back and elevation perception. See [Blauert Filter](ICST-AmbiEncoder#blauert-filter). |
| Animator | Timeline in the Multi-Encoder that moves and transforms groups in sync with the DAW. See [ICST Animator](ICST-Animator). |
| Movement clip / Action clip | Animator clips: a movement moves the group point along a path, an action rotates, stretches or jitters the sources around it. |

## Decoder

| Term | Explanation |
| ---- | ----------- |
| Channel weights | Weighting of the B-format channels per order before decoding. |
| In-phase | Weighting that avoids signals in opposite phase on the far side of the listener; smooth, but less sharp. |
| Max-rE | Weighting that maximizes the energy concentration in the direction of the source; sharper than In-phase. |
| Basic | All weights 1 (no weighting). |
| Multi-Decoder mode | Up to four decoder units in one Decoder, each with its own speaker subset, order, weighting and filters. See [Multi-Decoder mode](ICST-AmbiDecoder#multi-decoder-mode). |
| Delay compensation | Delay applied to closer speakers so that the sound of all speakers arrives at the center at the same time. |
| Presentation mode | Decoder radar mode that shows the sources of all Encoders that send their positions via OSC. Edit mode off. See [Edit mode and presentation mode](ICST-AmbiDecoder#edit-mode-and-presentation-mode). |

## Control

| Term | Explanation |
| ---- | ----------- |
| OSC | Open Sound Control: network protocol for controlling the plugins from other software or devices. See [OSC](OSC). |
| Standard OSC | The predefined ICST AmbiPlugins OSC messages, e.g. `/icst/ambi/source/xyz`. |
| User defined OSC | Own OSC patterns with placeholders or JavaScript, defined in the [OSC In](ICST-AmbiEncoder#osc-in) tab. See [Tutorials](Tutorials#osc-snippets). |
| Preset | Saved settings (sources, distance encoding, speakers, decoding, filters, OSC). See [Preset Manager](ICST-AmbiDecoder#preset-manager). |
