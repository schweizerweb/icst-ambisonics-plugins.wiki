## Video Tutorials

> [!TIP]
> * **Online guide:** [ambisonics.ch – ICST Ambisonics Plugins](https://ambisonics.ch/icst-ambisonics-plugins/01_overview/)
> * **Videos:** [youtube.com/@ZHDK_ICST/videos](https://www.youtube.com/@ZHDK_ICST/videos)

### ICST Ambisonics Plugins series

<table>
<tr>
<td align="center" width="33%"><a href="https://www.youtube.com/watch?v=2GXb5tbqW1Y"><img src="https://img.youtube.com/vi/2GXb5tbqW1Y/mqdefault.jpg" alt="01 – How to Install" width="100%"></a><br><b>01 – How to Install</b></td>
<td align="center" width="33%"><a href="https://www.youtube.com/watch?v=-U0t8sjeTsw"><img src="https://img.youtube.com/vi/-U0t8sjeTsw/mqdefault.jpg" alt="02 – Encoder and Routing" width="100%"></a><br><b>02 – Encoder and Routing</b></td>
<td align="center" width="33%"><a href="https://www.youtube.com/watch?v=7_s-jaUQa14"><img src="https://img.youtube.com/vi/7_s-jaUQa14/mqdefault.jpg" alt="03 – OSC Part 1" width="100%"></a><br><b>03 – OSC Part 1</b></td>
</tr>
</table>

### Online guide on ambisonics.ch

The [online guide](https://ambisonics.ch/icst-ambisonics-plugins/01_overview/) explains the complete workflow in REAPER, step by step. Good starting points:

| Topic | Page |
| ----- | ---- |
| First working session | [Quick Start](https://ambisonics.ch/icst-ambisonics-plugins/04_quick_start/) → [Step by Step Setup](https://ambisonics.ch/icst-ambisonics-plugins/06_step_by_step_setup/) |
| Templates | [Track Templates](https://ambisonics.ch/icst-ambisonics-plugins/05_open_track_templates/) |
| Export | [Render B-Format in REAPER](https://ambisonics.ch/icst-ambisonics-plugins/12_render_bformat/) |
| Tips | [Best Practices](https://ambisonics.ch/icst-ambisonics-plugins/17_best_practices/), [Shortcuts](https://ambisonics.ch/icst-ambisonics-plugins/07_shortcuts/) |

## OSC Snippets

The following snippets are user defined OSC In patterns for the Encoder ([OSC In](ICST-AmbiEncoder#osc-in) tab). They are also available in the plugin as presets (**presets...**). For the standard messages that need no definition, see [OSC](OSC).

### Placeholders

| Placeholder | Meaning |
| ----------- | ------- |
| `{x}`, `{y}`, `{z}` | Real X/Y/Z coordinates |
| `{a}`, `{e}`, `{d}` | Real A/E/D coordinates |
| `{sx}`, `{sy}`, `{sz}` | Scaled X/Y/Z coordinates (0..1) |
| `{sa}`, `{se}`, `{sd}` | Scaled A/E/D coordinates (0..1) |
| `{i}` | Index |
| `{n}` | Name |
| `{g}` | Gain |
| `{c}` | Color |
| `{s*,[low],[high]}` | User defined scaling, e.g. `{sx,-0.5,0.5}` |
| `{s*,[low],[zero],[high]}` | Dual scaling (sx, sy, sz, se), e.g. `{sz,1.0,0.1,1.0}` |
| `{ci,[int]}`, `{cf,[float]}`, `{cs,[string]}` | Constant integer, float or string value (used as filter) |
| `{}` | Ignored argument |

### Simple demo

```
/demo/{i} {x} {y}
```

The source index is taken from the address, X and Y from the arguments. Example message: `/demo/3 0.5 -0.2`.

### Group position and stretch (JavaScript)

OSC message:

```
/jsdemo/*
```

Action script:

```js
// demo that handles XY-plane group manipulation
// incoming OSC example: /jsdemo/1 0.5 0.5 0.5

i = s.path(2);      // index is taken from the second path element
x = s.arg(1);       // X is taken from the 1st argument
y = s.arg(2);       // Y is taken from the 2nd argument
z = s.getGroupZ(i); // Z is taken from the current position (to not change it)
stretch = s.arg(3); // The absolute stretch factor is taken from the 3rd argument

// now call the method for setting the group position
s.setGroupXYZ(i, x, y, z);

// and then call the setter for the absolute stretch
ret = s.setGroupStretch(i, stretch);

// custom error handling: only the last error is displayed
if(ret != true)
    s.reportError("We had an error in setting absolute stretch!");
```

### IanniX cursor

```
ci1:/cursor {cf,2} {} {} {} {} {x} {y} {z}
```

Reads X/Y/Z coordinates from the IanniX cursor message. This example filters for cursor *2* (`{cf,2}`) and applies the coordinates to source *1*.

### IanniX cursor (JavaScript)

OSC message:

```
/cursor
```

Action script:

```js
// demo that parses IanniX cursor messages using JS

i = 2;          // hard coded channel index
c = s.arg(1);   // cursor index from IanniX, used for filtering

if(c==2)
{
    x = s.arg(6);   // X is taken from the 6th argument
    y = s.arg(7);   // Y is taken from the 7th argument
    z = s.arg(8);   // Z is taken from the 8th argument
    s.setXYZ(i, x, y, z);   // finally set the new position
}
```

Same as above, using JavaScript, but applies the coordinates to source *2*.
