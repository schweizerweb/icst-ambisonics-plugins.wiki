# ICST AmbiEncoder

<img src="Screenshot_Encoder_2.3.1.png" width=250>

## General

AmbiEncoder-Plugins comes in two versions:

* Mono-Encoder (Mono-Sources)
* Multi-Encoder (up to 64 Mono-Sources).

Since Version 3.0, the ICST Ambisonics Plugins are shipped with variable ambisonics order. The order can be defined in the settings window. This allows to switch between orders without recreating spatial information.

>[WARNING]
>Depending on the plug-in host, higher orders may be unavailable. Some hosts notify plugins about their number of available channels, others simply ignore non-existing channels.

### Input

Audio signal:

* A Mono Audio Signal for Mono-Encoder
* Up to 64 Mono Channels for Multichannel-Version

Automation parameters:

* Cartesian Coordinates: X/Y/Z  for each Input channel (absolute if individual, relative if connected to a group)
* Individual Gain for each Input channel
* Cartesian Coordinates: X/Y/Z  for up to 8 group points
* Rotation Quaternion for up to 8 groups.
* Stretch factor for up to 8 groups

### Output

B-format according to the following standards:

* [ACN channel order](https://ambisonics.ch/post/ambisonic-channels-sequence)
* SN3D normalization

## Settings <img src=settings.png height=30>

Click on the settings button opens an always-on-top window, containing all plugin settings. The individual tabs are described here:

### Sources

![Settings_Sources](Screenshot_Encoder_2.3.1_Sources.png)
This sections defines the source points (= audio channels) and optional group points.
| Parameter        | Description    |   |
| ------------- |:-------------| -----:|
| Group Mode      | Defines wheather group points or the individual source points are the "source of truth". In group mode, the coordinates of the individual sources are interpreted as relative to the group point. | deprecated |
| Ambisonics order | Defines the ambisonics order of the output. Make sure, the required number of channels (in brackets) are lower or equal the actual number of used audio channels. | |
| Distance Scaler | The automation parameters are, due to the nature of automation parameters, limited to a certain range (-1...+1). In order to allow positions outside of this box, as well as later scaling to different room sizes, a conversion between automation parameter coordinates and "real" coordinates is performed. The distance scaler defines the highest possible value of X-, Y- and Z-coordinates. Using a tan/atan-compression, an infinite space can also be projected to the given -1...+1-space (check box "Infinite"). | |
| Master gain | A master gain can be applied to ALL audio sources. This allows easy compensation of volume reduction due to B-format level-security-limits. **Note: Using values higher than 0 can result in distortion and physical system damage and health injuries. Be careful and use it only if you know, what you do!** | |
| Sources | Each source can be activated/deactivated individually. A deactivated audio source will not be processed and has therefore no CPU usage. For each source, the following parameters can be configured: <ul><li> Audio Channel (CH): Source definitions can be moved to other (physical) channels using the up/down buttons</li><li>Name: The name displayed in the radar view and used for OSC commands</li><li>XYZ/AED coordinates: According to the defined limits of the distance scaler. (Data base is always XYZ)</li><li>Gain [dB]: An individual gain can be applied to each audio source.</li><li>Color: The color for displaying the source can be selected by clicking on the color field.</li></ul> | Multiencoder only |
| Groups | Up to 8 groups can be defined for position manipulation, affecting multiple audio sources at the same time. For each group, the following parameters can be defined:<ul><li>Channel (CH): Defines the automation parameter channels, used for this group point</li><li>Name: The name displayed in the radar view and used for OSC commands</li><li>XYZ/AED coordinates: Same as above</li><li>Points: Displays the number of attached audio sources, click on "Edit" allows to add/remove group sources</li><li>Color: Same as above | Multiencoder only |
| Presets | Presets, containing all information of this page (including distance encoding), can be saved (button "save"), loaded (drop down list) and exported/imported/deleted/reset (button "manage..."). | Multiencoder only |

### Encoding

![Settings_Encoding](Screenshot_Encoder_2.3.1_Encoding.png)

| Parameter        | Description    |
| ------------- |:-------------|
| Enable Doppler | Doppler calculation can be enabled/disabled per Encoder instance (this setting will be used for all sources within this instance). |
| Distance Encoding | Distance encoding is an optional feature and can be enabled/disabled using the first checkbox. Distance encoding presets can be saved and loaded independently from other presets. For more information, see [Encoder_DistanceEncoding](/Encoder_DistanceEncoding.md) |
| Air Absorbtion | Adds additional impression of distance using a desiatnce dependent filter. For more information, see [Encoder_DistanceEncoding](/Encoder_DistanceEncoding.md)  |

### Radar

![Settings_Radar](Screenshot_Encoder_2.3.1_Radar.png)

In this section, the radar display settings are defined.

| Parameter        | Description    |
| ------------- |:-------------|
| Point Scaler | Allows increasing/decreasing the display size of source points |
| Group Point Scaler | Same as above for group points |
| Zoom Center X/Y/Z | Defines the coordinate of the radar center |
| Zoom Radius | Defines the zoom level |

### OSC In

![Settings_OSC_In](Screenshot_Encoder_2.3.1_OSC_In.png)

This section configures OSC receiving. Receiving can be globally turned on/off, listening for standard ICST AmbiPlugin OSC messages can be enabled/disabled. **Show OSC Log** opens a new window, showing all incoming OSC messages; can be used for debugging incoming OSC messages. Warnings can optionally be hidden. A detailled report of received messages will be created in real-time. Invalid messages will be marked with red color and have a description about why it failed.

**Note: Flooding the log with high frequent OSC messages can slow down the Encoder and defer user interactions.**  

In the lower section, user defined OSC commands can be defined, optionally with an action script (JavaScript). Row colors show activity of the respective OSC message (Red = Syntax error; Yellow = Syntax ok, no activity; Green = Receiving active). More information about the syntax can be found in the help section <img src="help.png" width=15>.

### OSC Out

![Settings_OSC_Out](Screenshot_Encoder_2.3.1_OSC_Out.png)

#### Internal

This option allows the Encoder to send the positions of the active sources to the decoder for the position overview. The positions will be sent using the defined time interval. Make sure, it's lower than the Timeout defined in the Decoder plugin. The format of this OSC message is proprietary, therefore undocumented and should not be used for other purposes!

#### External

Send Positions for External Usage: The positions of the audio sources can be sent as OSC message to a defined target/port. If "Continuous" is selected, positions are sent with the defined interval, independent of position changes, otherwise messages are triggered by position changes and the update rate is limited to the defined interval. In the list, there are 4 predefined OSC messages (yellow), which can be individually enabled/disabled. It is further possible to define own message styles, the specification can be found at the help button <img src="help.png" width=15> on the user interface. Presets can be defined recalled.

#### Traffic estimation

To help the user estimating the generated network traffic, an indication is displayed at the bottom left corner of the window.
