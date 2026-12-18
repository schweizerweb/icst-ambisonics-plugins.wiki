> See also in the online guide: [Installation](https://ambisonics.ch/icst-ambisonics-plugins/02_installation/) · [Downloads](https://ambisonics.ch/icst-ambisonics-plugins/08_downloads/)

## Download

The current release is available on GitHub: [Download Latest Release](https://github.com/schweizerweb/icst-ambisonics-plugins/releases/latest). Version 4.0.0 provides the following installers:

| System | File |
| ------ | ---- |
| macOS | `ICST_AmbiPlugins_macOS_4.0.0.pkg` |
| Windows (64 bit) | `ICST_AmbiPlugins_Windows_4.0.0.exe` |
| Linux (Debian/Ubuntu) | `icst-ambiplugins_4.0.0_all.deb` |

Releases before version 3 can be found on the [Bitbucket repository](https://bitbucket.org/christian_schweizer/icst-ambisonics-plugins/downloads/).

## Plugin formats

| System | Version | VST3 | AU | LV2 |
| ------ | ------- | ---- | -- | --- |
| macOS | ≥ 10.13 | ✓ | ✓ | ✓ |
| Windows | ≥ 10 | ✓ | – | ✓ |
| Linux | experimental | ✓ | – | ✓ |

* The LV2 version currently does **not** support automation parameters.
* On Windows, 100% display scaling is recommended.

## Plugins

After the installation, the host lists three plugins (vendor ICST):

| Plugin | Channels | Description |
| ------ | -------- | ----------- |
| **AmbiEncoder** | 1 in | Mono-Encoder, see [ICST AmbiEncoder](ICST-AmbiEncoder#mono-encoder) |
| **AmbiEncoder_64** | up to 64 in | Multi-Encoder with groups and [Animator](ICST-Animator) |
| **AmbiDecoder** | up to 64 out | Decoder, see [ICST AmbiDecoder](ICST-AmbiDecoder) |

The Ambisonics order is set in the plugin settings, so one plugin covers all orders. The number of B-format channels is (order + 1)², e.g. 16 channels for 3rd order and 64 channels for 7th order. The track in the host must have enough channels.

## Installation

### macOS

Open the `.pkg` file and follow the installer. The components can be selected individually:

* ICST Ambisonics Plugins VST3
* ICST Ambisonics Plugins AU
* ICST Ambisonics Plugins LV2
* Reaper Project Templates
* Reaper Track Templates

The REAPER templates are copied to `~/Library/Application Support/REAPER/`.

### Windows

Run the `.exe` installer. By default, the VST3 plugins are installed to `C:\Program Files\Common Files\VST3`. The components are the same as on macOS, without AU. The installer also installs the Microsoft Visual C++ runtime if needed. The REAPER templates are copied to the REAPER folder in `%APPDATA%`.

### Linux

Install the package with root rights, e.g.:

```
sudo apt install ./icst-ambiplugins_4.0.0_all.deb
```

The plugins are installed to `/usr/lib/vst3` and `/usr/lib/lv2`. For the user who ran `sudo`, links are created in `~/.vst3` and `~/.lv2`, and the REAPER templates are copied to `~/.config/REAPER/`.

## REAPER templates

The installer contains templates for [REAPER](https://www.reaper.fm):

| Type | Templates |
| ---- | --------- |
| Project templates | `ICST_AmbiPlugins_MonoEncoder`, `ICST_AmbiPlugins_MultiEncoder` |
| Track templates (ICST_AmbiPlugins) | Multi-Encoder (8 and 16 sources), Decoder, and decoder setups for ICST rooms (IA Space, KompStudio, Labor) |
| Track templates (ICST_AmbiPlugins_3rdParty) | AMBEO A-to-B, ATMOS 7.1.4, B-format FX (IEM), DearVR binaural, RØDE Soundfield, ZYLIA mic input |

The templates in *ICST_AmbiPlugins_3rdParty* need third-party plugins. More information: [Track Templates](https://ambisonics.ch/icst-ambisonics-plugins/05_open_track_templates/) in the online guide.

> [!NOTE]
> If a previous version of the ICST AmbiPlugins is installed, clean up the REAPER template folders manually before installing the new version.

## Upgrading

> [!IMPORTANT]
> Since version 3, all orders are combined in one plugin. Version 3 and later are **not compatible** with sessions created with version 2 or older.

Since version 4.0, the old Animator of the Encoder settings was replaced by the new [ICST Animator](ICST-Animator).

## Help and feedback

* Issues and feedback: [GitHub Issues](https://github.com/schweizerweb/icst-ambisonics-plugins/issues)
* Source code: [GitHub](https://github.com/schweizerweb/icst-ambisonics-plugins)
* Guide, tutorials, blog: [ambisonics.ch](https://ambisonics.ch/icst-ambisonics-plugins/01_overview/)
