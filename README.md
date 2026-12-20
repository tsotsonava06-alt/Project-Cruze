# Project Cruze

[Open the 3D simulator](https://tsotsonava06-alt.github.io/Project-Cruze/) · [Report an issue](https://github.com/tsotsonava06-alt/Project-Cruze/issues)

Explore a 2014 Chevrolet Cruze LT from the driver’s seat, trace a simulated coolant leak, or take the 1.4L turbo engine apart on a virtual workbench. Created by [@tsotsonava06-alt](https://github.com/tsotsonava06-alt).

![Translucent Cruze with repair markers and the body opacity slider](exterior.png)

## Try it in a minute

1. Drag to rotate the car and scroll or pinch to zoom. Open **Hood** and move **Opacity** to see how the engine fits.
2. Select **Water pump** and choose **Both** under Fault display mode to see a pin and a highlighted part.
3. Choose **Engine Alone** → **Explode Engine** to separate the assemblies. Reassemble them and choose **Idle**.
4. Switch to **Dyno**. Hold **Space** or **Hold Gas** and watch RPM, boost and gear change. Slide Volume to zero for silence.
5. Choose **Reset view** to return to the exterior. This leaves your repair entries intact.

![Exploded engine view with the cooling, belt drive and intake assemblies](engine.png)

## Repair ledger and offline use

**Repairs** opens eight example jobs. Set a budget in Georgian lari (₾), record each expense once and mark completed work separately. **Vehicle Specs** shows progress and spending.

Entries stay in your browser. **Save updated HTML copy** downloads a self-contained version with your entries included. Keep that copy private if it contains personal expenses. For a fresh offline version, download the repository ZIP, extract it and open `index.html` in a WebGL-capable browser. No build tools or server are required.

## Version history

| Version | Changes |
| --- | --- |
| 4.3 | Paired fault pins, revised belt routing, detailed battery and airbox, vehicle specs and live ledger totals |
| 4.2 | Embedded GLB body, six audio clips, driver-view occlusion and selectable fault display |
| 4.0 | Offline rendering, repair tracking and engine inspection |

## Roadmap

Planned experiments include Blender material refinements, animated engine internals and more fault scenarios. To suggest a change, open an issue with the view, browser and steps needed to reproduce it.

## Credits and scope

Independent educational project. The model, fault locations, gauges and dyno readings are illustrative. The simulator does not connect to a real vehicle or diagnose faults.

Three.js r128, OrbitControls and GLTFLoader are bundled with the Three.js MIT notice in `index.html`. The body model and audio clips are included with permission. No separate reuse license is granted for those assets.
