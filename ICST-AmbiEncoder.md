> See also in the online guide: [ICST Encoders](https://ambisonics.ch/icst-ambisonics-plugins/10_icst_encoders/)

<img src="Screenshot_Encoder_4.0.0.png" width=300>

## General

The AmbiEncoder comes in two versions:

* [Mono-Encoder](#mono-encoder): one mono source
* Multi-Encoder: up to 64 mono sources and 8 groups

Since version 3.0, the ICST Ambisonics Plugins have a variable ambisonics order. The order is set in the settings window, so it can be changed without recreating the spatial information.

Since version 4.0, the Multi-Encoder contains the [Animator](ICST-Animator), a timeline for moving and transforming groups in sync with the DAW transport.

### Main window

| Control | Description |
| ------- | ----------- |
| <img src=settings.png height=30> Settings | Opens the settings window (see below) |
| <img src=help.png height=30> Help | Opens the help window (radar interaction, OSC syntax) |
| <img src="Encoder_4.0.0_Animator_Buttons.png" height=30> Animator (Multi-Encoder only, see [Mono-Encoder](#mono-encoder)) | The play button switches the Animator on/off, the film reel button opens the Animator window. Both are highlighted while the Animator is active. See [ICST Animator](ICST-Animator). |
| Radar | Top view (X/Y) and front view (X/Z). See [Radar Interaction](Radar-Interaction). |

The toolbar below the radar, with the point info line on the right:

![Radar toolbar](Encoder_4.0.0_Radar_Toolbar.png)

| Button | Description |
| ------ | ----------- |
| Delete | Delete selected point(s)/group(s) |
| Group | Group selected sources (Multi-Encoder) |
| Ungroup | Ungroup sources, removes the group point (Multi-Encoder) |
| Sphere | Toggle between full and half sphere display |
| XYZ/AED | Toggle the position display of the point info line between cartesian (XYZ) and polar (AED) coordinates |

The **point info line** shows the selected point: channel (CH), name and position, e.g. `CH1  Name: G1  A: 243.89°  E: 0.00°  D: 2.734`. Values can be changed by clicking them; with several points selected, Shift+click changes all selected points.

> [!WARNING]
> Depending on the plug-in host, higher orders may be unavailable. Some hosts notify plugins about their number of available channels, others simply ignore non-existing channels.

### Mono-Encoder

<img src="Screenshot_Encoder_4.0.0_Mono.png" width=300>

The Mono-Encoder (1 in, up to 64 out) encodes a single source. The info line below the radar shows its name and position. It has the same settings window, help and radar as the Multi-Encoder, without the group functions.

> [!NOTE]
> The Animator buttons (1) are also shown in the Mono-Encoder, but the **Animator does not work in the Mono-Encoder**. The Animator moves groups, and the Mono-Encoder has none. Use the Multi-Encoder for animations.

### Input

Audio signal:

* Mono-Encoder: one mono audio signal
* Multi-Encoder: up to 64 mono channels

Automation parameters:

* Cartesian coordinates X/Y/Z for each input channel (absolute if individual, relative if connected to a group)
* Individual gain for each input channel
* Cartesian coordinates X/Y/Z for up to 8 group points
* Rotation quaternion for up to 8 groups
* Stretch factor for up to 8 groups

### Output

B-format according to the following standards:

* [ACN channel order](https://ambisonics.ch/ambisonics-101/#4-what-is-b-format)
* SN3D normalization

## Settings <img src=settings.png height=30>

A click on the settings button opens an always-on-top window with all plugin settings. The individual tabs are described below.

### Sources

<img src="Screenshot_Encoder_4.0.0_Settings_Sources.png" width=700>

*Tab Sources of the Multi-Encoder 4.0: ambisonics order, distance scaler and master gain at the top, then the source list and the groups (here 6 sources in the groups G1 and G2).*

Details in version 4.0: Blauert filter per source (1), source selection via *Edit...* (2) and group context menu (3):

![Settings_Sources](Screenshot_Encoder_4.0.0_Sources.png)

This tab defines the source points (= audio channels) and optional group points.

| Parameter        | Description    |
| ------------- |:-------------|
| Ambisonics order | Defines the ambisonics order of the output. Make sure that the required number of channels (in brackets) is lower than or equal to the number of audio channels of the track. |
| Distance Scaler | The automation parameters are, due to the nature of automation parameters, limited to a certain range (-1...+1). In order to allow positions outside of this box, as well as later scaling to different room sizes, a conversion between automation parameter coordinates and "real" coordinates is performed. The distance scaler defines the highest possible value of X-, Y- and Z-coordinates. Using a tan/atan-compression, an infinite space can also be projected to the given -1...+1-space (check box "Infinite"). |
| Master gain | A master gain can be applied to ALL audio sources. This allows easy compensation of volume reduction due to B-format level-security-limits. **Note: Using values higher than 0 can result in distortion and physical system damage and health injuries. Be careful and use it only if you know what you are doing!** |

The following parameters are available in the **Multi-Encoder** only:

| Parameter        | Description    |
| ------------- |:-------------|
| Sources | Each source can be activated/deactivated individually. A deactivated audio source will not be processed and has therefore no CPU usage. For each source, the following parameters can be configured: <ul><li> Audio Channel (CH): Source definitions can be moved to other (physical) channels using the up/down buttons</li><li>Name: The name displayed in the radar view and used for OSC commands</li><li>XYZ/AED coordinates: According to the defined limits of the distance scaler. (internally, positions are always stored as XYZ)</li><li>M & S: Mute and solo per source</li><li>Blauert: Enables the Blauert filter for this source (since 4.0, see [Encoding](#encoding))</li><li>Gain [dB]: An individual gain can be applied to each audio source.</li><li>Color: The color for displaying the source can be selected by clicking on the color field.</li></ul> |
| Groups | Up to 8 groups can be defined for position manipulation, affecting multiple audio sources at the same time. For each group, the following parameters can be defined:<ul><li>Channel (CH): Defines the automation parameter channels, used for this group point</li><li>Name: The name displayed in the radar view and used for OSC commands</li><li>XYZ/AED coordinates: Same as above</li><li>Stretch and Rotation: Current stretch factor and rotation quaternion of the group</li><li>Points: Displays the number of attached audio sources, click on "Edit..." opens a selection of all 64 sources; ticked sources belong to the group</li><li>Color: Same as above</li></ul>Right-click on a group opens a context menu (since 4.0):<ul><li>Reset Stretch</li><li>Reset Rotation</li><li>Apply color to sources: applies the group color to all its sources</li></ul> |
| Presets | Presets, containing all information of this page (including distance encoding), can be saved (button "save"), loaded (drop down list) and exported/imported/deleted/reset (button "manage..."). |

### Encoding

<img src="Screenshot_Encoder_4.0.0_Encoding.png" width=600>

*Tab Encoding in version 4.0: Doppler effect, Blauert filter, distance encoding (with the list of encoding modes opened) and air absorption.*

| Parameter        | Description    |
| ------------- |:-------------|
| Doppler effect | Doppler calculation can be enabled/disabled per Encoder instance (this setting will be used for all sources within this instance). |
| Blauert filter | Since 4.0. Enables the direction-dependent Blauert filter for this Encoder instance. The filter is applied to the sources whose *Blauert* checkbox is ticked in the Sources tab. Mode: *Standard* or *Height Only*. Intensity Factor: 0.1 ... 5.0. For more information, see below. |
| Distance Encoding | Distance encoding is an optional feature and can be enabled/disabled using the first checkbox. Distance encoding presets can be saved and loaded independently from other presets. For more information, see below. |
| Air Absorption | Adds an additional impression of distance with a distance-dependent filter. For more information, see below. |

### Radar

<img src="Screenshot_Encoder_4.0.0_Radar.png" width=600>

In this section, the radar display settings are defined.

| Parameter        | Description    |
| ------------- |:-------------|
| Point Scaler | Allows increasing/decreasing the display size of source points |
| Group Point Scaler | Same as above for group points (0.2 ... 4) |
| Label in Point | Draws the point label (name) inside the point instead of next to it |
| Zoom Center X/Y/Z | Defines the coordinate of the radar center |
| Zoom Radius | Defines the zoom level |
| Reset | Resets the zoom to the default center and radius (same as the Home key in the radar) |

### OSC In

![Settings_OSC_In](Screenshot_Encoder_4.0.0_OSC_In.png)

The info button <img src="help.png" width=15> of a definition shows the allowed placeholders (see [Tutorials](Tutorials#placeholders)).

This section configures OSC receiving.

| Setting | Description |
| ------- | ----------- |
| Receive OSC | Turns OSC receiving on/off globally |
| Port | Receive port (default: 50001) |
| Listen for Standard OSC | If enabled, the Encoder reacts to the standard ICST AmbiPlugins messages (see [OSC](OSC)). Otherwise only user defined patterns are evaluated. |
| Show OSC Log | Opens a window showing all incoming OSC messages in real time, for debugging. Invalid messages are marked red, with a description why they failed. Warnings can optionally be hidden (*hide warnings*). |
| Definitions | List of user defined OSC patterns (see below), with **add**, **delete** and **presets...** to save and load sets of definitions |

**Note: Flooding the log with high-frequency OSC messages can slow down the Encoder and delay user interactions.**

In the lower section, user defined OSC commands can be defined, optionally with an action script (JavaScript). Row colors show activity of the respective OSC message (Red = Syntax error; Yellow = Syntax ok, no activity; Green = Receiving active). More information about the syntax can be found in [Tutorials](Tutorials#osc-snippets) and in the help section <img src="help.png" width=15>.

Since version 3.2, the following JavaScript methods are available in addition to the position methods: `s.getGain([index])`, `s.setGain([index], [gain])`, `s.setName([index], [name])` and `s.setGroupName([index], [name])`. The complete list of methods is shown in the code editor of an OSC command.

### OSC Out

![Settings_OSC_Out](Screenshot_Encoder_4.0.0_OSC_Out.png)

#### Internal

This option allows the Encoder to send the positions of the active sources to the decoder for the position overview. The positions will be sent using the defined time interval. Make sure it is lower than the timeout defined in the Decoder plugin. The format of this OSC message is proprietary, therefore not documented and should not be used for other purposes.

#### External

The positions of the audio sources and groups can be sent as OSC messages to any number of targets. If "Continuous" is selected, positions are sent with the defined interval, independent of position changes, otherwise messages are triggered by position changes and the update rate is limited to the defined interval.

Each row of the target list defines one target:

| Column | Description |
| ------ | ----------- |
| Enable | Switches the target on/off |
| Host | IP address of the receiver |
| Port | Target port |
| OSC-Message | Message format. There are 4 predefined OSC messages (yellow): *ICST AmbiPlugins Standard XYZ Name*, *AED Name*, *XYZ Index* and *AED Index*. Custom message formats are also possible; the specification is shown by the help button <img src="help.png" width=15> on the user interface. |
| Type | Since 4.0. What is sent: *All Sources*, *All Groups*, *All Sources & Groups* or *Select...* |
| ... | With type *Select...*, opens a selection of individual sources and groups |

![Settings_OSC_Out_Select](Screenshot_Encoder_4.0.0_OSC_Out_Select.png)

With type *Select...*, the **...** button opens a list of all 64 sources and 8 groups; ticked entries are sent by this target.

> [!WARNING]
> The selection refers to the **position in the list**. If sources or groups are reordered, added or removed later, the target may send different data.

Target configurations can be saved and recalled with **presets...**.

#### Traffic estimation

An estimate of the generated network traffic is displayed in the bottom left corner of the window.

## Distance Encoding

AmbiEncoder comes with four different distance encoding options. They are selected with **Encoding Mode** in the [Encoding](#encoding) tab; the graph shows the resulting attenuation over the relative distance. Parameters that are not used by the selected mode are greyed out.

<img src="Screenshot_Encoder_4.0.0_Distance_Encoding.png" width=600>

### Standard

This encoding is based on: Martin Neukom - Ambisonics User Defined Opcodes for Csound. The radius of the unit circle around the coordinate origin can be defined (default 0.1). Therefore the distance is being scaled according to this radius:

$$ scaledDistance = distance* { 1 \over unitCircleRadius } $$

The following gains are applied:

| Channel | Formula |
| --- | --- |
| W | $\Large atan(scaledDistance*{\pi \over 2}) \over scaledDistance * {\pi \over 2}$ |
| All other | $\Large (1 - e^{-scaledDistance}) * atan(scaledDistance * {\pi \over 2}) \over scaledDistance * {\pi \over 2}$ |

### Advanced

This method is based on the formulas above, extended with two user-definable variables (advancedFactor, advancedExponent) that affect the shape of the curve **outside the unit circle**:

All channels are multiplied with the result of the following expression: 

$$ \Large (1 - advancedFactor * (distance - unitCircle))^{advancedExponent} $$

### Exponential and Inverse Proportional

These algorithms are approximations of the distance encoding algorithms used by the ICST MaxMSP Ambisonics Externals. The curve is separated into two sections, inside/outside the unit circle.

Inside (same formula for both algorithms):

| Channel | Formula |
| ------- | ------- |
| W | $\Large 1$ |
| All other | $\Large {(distance*{1 \over unitCircle})^{-centerCurve}}*(1-dbUnit)+dbUnit$ |

Outside (for all channels):

| Method | Formula |
| ------ | ------- |
| Exponential | $\Large 10^{ (distance-unitCircle)*{-dbUnit \over 20}}$ |
| Inverse Proportional | $\Large {(distance+(1-unitCircle))}^{-distanceAttenuation}$ |

## Blauert Filter

Since version 4.0, the Encoder can color each source depending on its direction, following the directional bands described by Jens Blauert (*Spatial Hearing*). Sounds are perceived in front, behind, above or below the listener partly because of characteristic boosts in certain frequency bands. The filter emphasizes these bands according to the source position and thereby supports front/back and elevation perception, especially on loudspeaker arrays with few layers and in binaural monitoring.

The filter is switched on in the [Encoding](#encoding) tab, where the mode (*Standard* or *Height Only*) and the Intensity Factor are set (1):

![Settings_Encoding_Blauert](Screenshot_Encoder_4.0.0_Blauert_Mode.png)

The filter consists of six peak filters. Their gain grows linearly with the Y coordinate (front/back) and the Z coordinate (above/below) of the source and is scaled by the Intensity Factor. The values below apply to a coordinate of ±1 at Intensity Factor 1:

| Band | Frequency | Active for | Gain |
| ---- | --------- | ---------- | ------------------------ |
| Rear | 1 kHz | sources behind the listener | +4 dB |
| Front low | 350 Hz | sources in front | +2 dB |
| Front high | 4 kHz | sources in front | +4 dB |
| Above | 8 kHz | sources above | +5 dB |
| Below high | 8 kHz | sources below | −4 dB |
| Below low | 700 Hz | sources below | +2.5 dB |

| Mode | Description |
| ---- | ----------- |
| Standard | Front/back and above/below bands are used. |
| Height Only | The front/back bands are ignored, the coloring depends on elevation only. Useful for a spherical presentation without frontal orientation. |

![Blauert Intensity](Screenshot_Encoder_4.0.0_Blauert_Intensity.png)

The **Intensity Factor** (0.1 ... 5.0) scales all band gains. Start with low values and compare with the filter switched off.

## Air Absorption

Air absorption is simulated in a simplified way: a first order low pass filter is applied with a cut-off frequency that depends on the distance of the source from the center. The *Intensity* parameter adjusts how strongly a change of distance affects the filter. The formula used is as follows:

$$\Large f_{cutoff} = 20000 * \exp({-0.1 * distance * intensity})$$

with:

$$\Large f_{cutoff} = max(f_{cutoff}, 10)$$

$$\Large f_{cutoff} = min(f_{cutoff}, {sampleRate \over 2})$$
