# SSJ-100 Flight Deck

Software and virtual models for building a mobile flight simulation rig based on the SSJ-100 aircraft. The project was developed during the Big Challenges intensive program at the Sirius Educational Center.

![Flight stick, rudder pedals, and throttle console under the monitors](docs/previews/hardware/flight-controls.jpg)

## The assembled simulator

![Assembled simulator with a flight stick, rudder pedals, throttle console, and instrument display](docs/previews/hardware/assembled-simulator.jpg)

The assembled prototype places the flight stick on the left, the rudder pedals in the center, and the throttle console on the right. The monitor shows the virtual flight instruments.

## Throttle console

<table>
  <tr>
    <td align="center"><img src="docs/previews/hardware/throttle-console-model.jpg" alt="3D model of the throttle console" height="245"></td>
    <td align="center"><img src="docs/previews/hardware/throttle-console-prototype.jpg" alt="Built throttle console with orange levers and lighting switches" height="245"></td>
  </tr>
  <tr>
    <td><strong>3D model.</strong></td>
    <td><strong>Built prototype.</strong> The physical console includes the levers and labeled switches for aircraft lighting.</td>
  </tr>
</table>

## Repository layout

| Directory | Contents |
| --- | --- |
| [`simulator/`](simulator/) | Panel package, instrument projects, configuration, and image assets |
| [`firmware/ard_sketch/`](firmware/ard_sketch/) | Arduino sketch for the physical controls |
| [`hardware/`](hardware/) | Exhibition stand 3D model |
| [`tools/`](tools/) | Windows camera-control script and legacy backup cleanup script |
| [`docs/previews/`](docs/previews/) | Simulator screenshots and hardware photos |
| [`archive/`](archive/) | Original project ZIP snapshot |

Open [`SSJ-100 Flight Deck.pak`](simulator/SSJ-100%20Flight%20Deck.pak) from the `simulator/` directory. The package loads its panel files by relative path, so keep the panel files and `images/` together.
