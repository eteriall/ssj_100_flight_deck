# SSJ-100 Flight Deck

A mobile cockpit prototype based on the Sukhoi Superjet 100, built during the Big Challenges program at the Sirius Educational Center. It has a flight stick, rudder pedals, a throttle console, and a monitor for the flight instruments. This repository contains the instrument panels, Arduino firmware, and an FBX model of the exhibition stand.

<p>
  <img src="docs/previews/hardware/flight-controls.jpg" alt="Flight stick, rudder pedals, and throttle console under the monitors" width="100%">
</p>

<p>
  <img src="docs/previews/hardware/assembled-simulator.jpg" alt="Assembled simulator with its controls and instrument display" width="100%">
</p>

## Hardware and controls

The flight stick sits on the left, the rudder pedals in the center, and the throttle console on the right. The console has switches for the navigation, beacon, strobe, landing, and taxi lights.

### Throttle console

<table>
  <tr>
    <td align="center"><img src="docs/previews/hardware/throttle-console-model.jpg" alt="3D model of the throttle console" height="245"></td>
    <td align="center"><img src="docs/previews/hardware/throttle-console-prototype.jpg" alt="Built throttle console with orange levers and lighting switches" height="245"></td>
  </tr>
  <tr>
    <td>3D model</td>
    <td>Built prototype</td>
  </tr>
</table>

## Simulator software

- **Instrument panels.** The panel projects in `simulator/` include airspeed, altitude, and artificial horizon displays.
- **Arduino firmware.** The sketch reads the position of the rudder, reverse thrust, air brake, and flap controls, along with the landing gear, brake, and lighting switches. It sends those readings over serial at 115200 baud.
- **X-Plane camera control.** The Windows script in `tools/CameraScript.py` listens for joystick input on UDP port 5005 and moves the mouse to pan the camera.

## Software requirements

| Task | Software |
| --- | --- |
| Open the instrument panels | SimInTech on Windows. The original SimInTech version is unknown. |
| Build or upload the controller firmware | Arduino IDE with the board selected for the physical controller. The sketch uses analog pin A6. |
| Use the camera-control script | X-Plane and Python on Windows, with PyAutoGUI, pywin32, and pyserial. The script also imports `sock`, which is missing from this repository. |
| View or edit the stand model | An application that imports FBX files, such as Blender. |

## Opening the flight deck package

Open [`SSJ-100 Flight Deck.pak`](simulator/SSJ-100%20Flight%20Deck.pak) in SimInTech. The package loads four `.prt` files by relative path, so keep the package, panels, and `images/` together under `simulator/`. See the [SimInTech package documentation](https://help.simintech.ru/26_paket_proektov/DIR_sinxronizaciya_proektov_v_pakete_proektov.html) for details on the file format.
