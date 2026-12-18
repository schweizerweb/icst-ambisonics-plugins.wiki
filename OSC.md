> See also in the online guide: [OSC](https://ambisonics.ch/icst-ambisonics-plugins/13_osc/) · [64 Sources (OSC)](https://ambisonics.ch/icst-ambisonics-plugins/13a_open_stage_control_64_sources/)

The ICST AmbiEncoder understands a set of standard OSC messages. They can be used to control sources, groups and distance encoding from external software or controllers (e.g. Max, Pure Data, SuperCollider, Open Stage Control, TouchOSC, IanniX). The same reference is available in the plugin: click on the help button <img src="help.png" width=15>.

## Receiving (OSC In)

Enable **Receive OSC** and **Listen for Standard OSC** in the [OSC In](ICST-AmbiEncoder#osc-in) tab of the Encoder settings. The default receive port is **50001**. If *Listen for Standard OSC* is disabled, only user defined patterns are evaluated.

Notes:

* Sources and groups can be addressed by **name** (string) or by **index** (integer, 1-based).
* Positions are interpreted according to the Distance Scaler of the Encoder.
* Angles are given in degrees. Azimuth follows the navigation convention (clockwise), see [ICST AmbiDecoder](ICST-AmbiDecoder#input).
* `[Mode]` for group positions: `1` moves the attached sources along, `0` moves the group point only.

In the plugin, the same list is shown in the help window on the tab **OSC Syntax**, grouped as below. Each entry can be expanded to show syntax, example and parameters.

<img src="Screenshot_Encoder_4.0.0_Help_OSC_Syntax.png" width="500">

### Point Manipulation

#### Set Source Position AED

```
/icst/ambi/source/aed [ChannelName] [Azimuth] [Elevation] [Distance]
```

| Parameter | Description |
| --------- | ----------- |
| ChannelName | Channel Name as String |
| Azimuth | Azimuth in Degrees as Int/Float |
| Elevation | Elevation in Degrees as Int/Float |
| Distance | Relative Distance as Int/Float (limits according to Scaler) |

Example: `/icst/ambi/source/aed 'S1' 45 10 0.8`

#### Set Source Position XYZ

```
/icst/ambi/source/xyz [ChannelName] [X] [Y] [Z]
```

| Parameter | Description |
| --------- | ----------- |
| ChannelName | Channel Name as String |
| X | X coordinate as Int/Float (limits according to scaler) |
| Y | Y coordinate as Int/Float (limits according to scaler) |
| Z | Z coordinate as Int/Float (limits according to scaler) |

Example: `/icst/ambi/source/xyz 'S2' 0.2 0.2 0.0`

#### Set Source Gain

```
/icst/ambi/source/gain [ChannelName] [Gain]
```

| Parameter | Description |
| --------- | ----------- |
| ChannelName | Channel Name as String |
| Gain | Gain in dB as Int/Float |

Example: `/icst/ambi/source/gain 'S1' -2.5`

#### Set Source (Index) Position AED

```
/icst/ambi/sourceindex/aed [ChannelIndex] [Azimuth] [Elevation] [Distance]
```

| Parameter | Description |
| --------- | ----------- |
| ChannelIndex | Channel Index as Int (1-based) |
| Azimuth | Azimuth in Degrees as Int/Float |
| Elevation | Elevation in Degrees as Int/Float |
| Distance | Relative Distance as Int/Float (limits according to Scaler) |

Example: `/icst/ambi/sourceindex/aed 1 45 10 0.8`

#### Set Source (Index) Position XYZ

```
/icst/ambi/sourceindex/xyz [ChannelIndex] [X] [Y] [Z]
```

| Parameter | Description |
| --------- | ----------- |
| ChannelIndex | Channel Index as Int (1-based) |
| X | X coordinate as Int/Float (limits according to scaler) |
| Y | Y coordinate as Int/Float (limits according to scaler) |
| Z | Z coordinate as Int/Float (limits according to scaler) |

Example: `/icst/ambi/sourceindex/xyz 2 0.2 0.2 0.0`

#### Set Source (Index) Gain

```
/icst/ambi/sourceindex/gain [ChannelIndex] [Gain]
```

| Parameter | Description |
| --------- | ----------- |
| ChannelIndex | Channel Index as Int (1-based) |
| Gain | Gain in dB as Int/Float |

Example: `/icst/ambi/sourceindex/gain 2 1.5`

#### Set Source (Index) Name

```
/icst/ambi/sourceindex/name [ChannelIndex] [Name]
```

| Parameter | Description |
| --------- | ----------- |
| ChannelIndex | Channel Index as Int (1-based) |
| Name | New name as String |

Example: `/icst/ambi/sourceindex/name 2 'flute'`

### Group Manipulation

#### Set Group Position AED

```
/icst/ambi/group/aed [GroupName] [Azimuth] [Elevation] [Distance] [Mode]
```

| Parameter | Description |
| --------- | ----------- |
| GroupName | Group Name as String |
| Azimuth | Azimuth in Degrees as Int/Float |
| Elevation | Elevation in Degrees as Int/Float |
| Distance | Relative Distance as Int/Float (limits according to Scaler) |
| Mode | 1 to move attached sources, 0 to move group point only |

Example: `/icst/ambi/group/aed 'G1' 135 0 0.1 1`

#### Set Group Position XYZ

```
/icst/ambi/group/xyz [GroupName] [X] [Y] [Z] [Mode]
```

| Parameter | Description |
| --------- | ----------- |
| GroupName | Group Name as String |
| X | X coordinate as Int/Float (limits according to scaler) |
| Y | Y coordinate as Int/Float (limits according to scaler) |
| Z | Z coordinate as Int/Float (limits according to scaler) |
| Mode | 1 to move attached sources, 0 to move group point only |

Example: `/icst/ambi/group/xyz 'G2' 0.1 0.1 0 0`

#### Stretch Group

Placement of points reaching area limits may be adjusted!

```
/icst/ambi/group/stretch [GroupName] [Distance]
```

| Parameter | Description |
| --------- | ----------- |
| GroupName | Group Name as String |
| Distance | Distance to stretch/shrink Distance of attached Sources to Group Point as Int/Float |

Example: `/icst/ambi/group/stretch 'G3' -0.1`

#### Set Group Stretch

Placement of points reaching area limits may be adjusted!

```
/icst/ambi/group/setstretch [GroupName] [Stretch]
```

| Parameter | Description |
| --------- | ----------- |
| GroupName | Group Name as String |
| Stretch | Absolute stretch factor used to stretch/shrink distances of attached sources to Group Point as Int/Float |

Example: `/icst/ambi/group/setstretch 'G3' 1.5`

#### Rotate around Group Point

Placement of points reaching area limits may be adjusted!

```
/icst/ambi/group/rotate [GroupName] [X] [Y] [Z]
```

| Parameter | Description |
| --------- | ----------- |
| GroupName | Group Name as String |
| X | Rotation angle around the X-Axis in degrees as Int/Float |
| Y | Rotation angle around the Y-Axis in degrees as Int/Float |
| Z | Rotation angle around the Z-Axis in degrees as Int/Float |

Example: `/icst/ambi/group/rotate 'G4' 0 0.01 0.1`

#### Set absolute rotation in Euler angles around Group Point

```
/icst/ambi/group/setrotation/euler [GroupName] [X] [Y] [Z]
```

| Parameter | Description |
| --------- | ----------- |
| GroupName | Group Name as String |
| X | Absolute rotation around the X-Axis in Degrees as Int/Float |
| Y | Absolute rotation around the Y-Axis in Degrees as Int/Float |
| Z | Absolute rotation around the Z-Axis in Degrees as Int/Float |

Example: `/icst/ambi/group/setrotation/euler 'G4' 0.0 10.0 90.0`

#### Set absolute rotation as quaternion around Group Point

```
/icst/ambi/group/setrotation/quaternion [GroupName] [Q1] [Q2] [Q3] [Q4]
```

| Parameter | Description |
| --------- | ----------- |
| GroupName | Group Name as String |
| Q1 | Quaternion value 1 as Int/Float |
| Q2 | Quaternion value 2 as Int/Float |
| Q3 | Quaternion value 3 as Int/Float |
| Q4 | Quaternion value 4 as Int/Float |

Example: `/icst/ambi/group/setrotation/quaternion 'G4' 0.1 0.01 0.2 0.04`

#### Rotate around Origin (0,0,0)

Placement of points reaching area limits may be adjusted!

```
/icst/ambi/group/rotateorigin [GroupName] [X] [Y] [Z] [Mode]
```

| Parameter | Description |
| --------- | ----------- |
| GroupName | Group Name as String |
| X | Rotation angle around the X-Axis in degrees as Int/Float |
| Y | Rotation angle around the Y-Axis in degrees as Int/Float |
| Z | Rotation angle around the Z-Axis in degrees as Int/Float |
| Mode | 1 to move attached sources, 0 to move group point only |

Example: `/icst/ambi/group/rotateorigin 'G5' 0 0 0.05 1`

### Distance Encoding

#### Standard

The standard distance encoding mode.

```
/icst/ambi/distanceencoding/standard [Radius]
```

| Parameter | Description |
| --------- | ----------- |
| Radius | Unit Circle Radius as Int/Float |

Example: `/icst/ambi/distanceencoding/standard 0.2`

#### Advanced

A modified version of the Standard formula with userdefinable weightings of factor and exponent.

```
/icst/ambi/distanceencoding/advanced [Radius] [Factor] [Exponent]
```

| Parameter | Description |
| --------- | ----------- |
| Radius | Unit Circle Radius as Int/Float |
| Factor | Advanced Factor as Int/Float |
| Exponent | Advanced Exponent as Int/Float |

Example: `/icst/ambi/distanceencoding/advanced 0.1 2.6 1.1`

#### Exponential

Exponential distance attenuation.

```
/icst/ambi/distanceencoding/exponential [Radius] [Unit] [Curve]
```

| Parameter | Description |
| --------- | ----------- |
| Radius | Unit Circle Radius as Int/Float |
| Unit | dB Unit as Int/Float |
| Curve | Center Curve as Int/Float |

Example: `/icst/ambi/distanceencoding/exponential 0.1 1.2 0.2`

#### Inverse Proportional

Inverse proportional distance attenuation.

```
/icst/ambi/distanceencoding/inverseproportional [Radius] [Unit] [Curve] [Attenuation]
```

| Parameter | Description |
| --------- | ----------- |
| Radius | Unit Circle Radius as Int/Float |
| Unit | dB Unit as Int/Float |
| Curve | Center Curve as Int/Float |
| Attenuation | Distance Attenuation as Int/Float |

Example: `/icst/ambi/distanceencoding/inverseproportional 0.1 1.2 0.2 1.3`

### Distance Encoding Advanced

#### Mode

```
/icst/ambi/distanceencoding/mode [Mode]
```

| Parameter | Description |
| --------- | ----------- |
| Mode | Encoding mode as Int: 0 = No Distance Encoding, 1 = Standard, 2 = Advanced, 3 = Exponential, 4 = Inverse Proportional |

Example: `/icst/ambi/distanceencoding/mode 1`

#### Unit Circle Radius

Applies to all encoding modes.

```
/icst/ambi/distanceencoding/unitcircle [Radius]
```

| Parameter | Description |
| --------- | ----------- |
| Radius | Unit Circle Radius as Int/Float |

Example: `/icst/ambi/distanceencoding/unitcircle 0.2`

#### Advanced Factor

Applies to encoding mode Advanced (2) only.

```
/icst/ambi/distanceencoding/advancedfactor [Factor]
```

| Parameter | Description |
| --------- | ----------- |
| Factor | Advanced Factor as Int/Float |

Example: `/icst/ambi/distanceencoding/advancedfactor 2.8`

#### Advanced Exponent

Applies to encoding mode Advanced (2) only.

```
/icst/ambi/distanceencoding/advancedexponent [Exponent]
```

| Parameter | Description |
| --------- | ----------- |
| Exponent | Advanced Exponent as Int/Float |

Example: `/icst/ambi/distanceencoding/advancedexponent 1.1`

#### dB Unit

Applies to encoding modes Exponential (3) and Inverse Proportional (4) only.

```
/icst/ambi/distanceencoding/dbunit [Unit]
```

| Parameter | Description |
| --------- | ----------- |
| Unit | dB Unit as Int/Float |

Example: `/icst/ambi/distanceencoding/dbunit 1.2`

#### Center Curve

Applies to encoding modes Exponential (3) and Inverse Proportional (4) only.

```
/icst/ambi/distanceencoding/centercurve [Curve]
```

| Parameter | Description |
| --------- | ----------- |
| Curve | Center Curve as Int/Float |

Example: `/icst/ambi/distanceencoding/centercurve 0.2`

#### Distance Attenuation

Applies to encoding mode Inverse Proportional (4) only.

```
/icst/ambi/distanceencoding/distanceattenuation [Attenuation]
```

| Parameter | Description |
| --------- | ----------- |
| Attenuation | Distance Attenuation as Int/Float |

Example: `/icst/ambi/distanceencoding/distanceattenuation 1.2`

## Sending (OSC Out)

In the [OSC Out](ICST-AmbiEncoder#osc-out) tab, positions can be sent to external targets (default port **50002**). The four predefined message formats are:

| Format | Sources | Groups (since 4.0) |
| ------ | ------- | ------------------ |
| ICST AmbiPlugins Standard XYZ Name | `/icst/ambi/source/xyz [Name] [X] [Y] [Z]` | `/icst/ambi/group/xyz [Name] [X] [Y] [Z]` |
| ICST AmbiPlugins Standard AED Name | `/icst/ambi/source/aed [Name] [A] [E] [D]` | `/icst/ambi/group/aed [Name] [A] [E] [D]` |
| ICST AmbiPlugins Standard XYZ Index | `/icst/ambi/sourceindex/xyz [Index] [X] [Y] [Z]` | `/icst/ambi/groupindex/xyz [Index] [X] [Y] [Z]` |
| ICST AmbiPlugins Standard AED Index | `/icst/ambi/sourceindex/aed [Index] [A] [E] [D]` | `/icst/ambi/groupindex/aed [Index] [A] [E] [D]` |

Whether sources, groups or both are sent is set per target with the **Type** column (*All Sources*, *All Groups*, *All Sources & Groups*, *Select...*).

### Point Info Output

The help tab **OSC Syntax** lists the source messages under *Point Info Output*. They use the same syntax as the receiving messages, so they can be sent to another Encoder directly:

<img src="Screenshot_Encoder_4.0.0_Help_OSC_Point_Info.png" width="600">

| Message | Parameters |
| ------- | ---------- |
| `/icst/ambi/source/aed [ChannelName] [Azimuth] [Elevation] [Distance]` | Name as String, Azimuth and Elevation in degrees, relative Distance (Int/Float) |
| `/icst/ambi/source/xyz [ChannelName] [X] [Y] [Z]` | Name as String, X/Y/Z coordinates (Int/Float) |

The messages sent by the Encoder can be received by another Encoder without changes, except the `groupindex` messages, which are output only.

User defined output formats are also possible; the placeholders (e.g. `{n}` name, `{i}` index, `{x}`, `{y}`, `{z}`, `{a}`, `{e}`, `{d}`) are listed in the help of the OSC Out tab.

## Examples

See [Tutorials](Tutorials#osc-snippets) for user defined OSC In patterns and JavaScript examples.
