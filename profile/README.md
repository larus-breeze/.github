<p align="center">
  <img src="img/larus_logo.png" width="110" alt="Larus logo">
</p>

<h2 align="center">Larus – open flight information system for gliders</h2>

<p align="center">
  INS-augmented satellite variometer · attitude (AHRS) · real-time wind · data logger<br>
  CAN · NMEA · WLAN · Bluetooth · works with <a href="https://github.com/XCSoar/XCSoar">XCSoar</a> and <a href="https://opensoar.de">OpenSoar</a>
</p>

### The system

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="img/display.jpg" width="400" alt="Larus displays"><br>
      <b>Display</b> – 57 mm instrument, Rust firmware
    </td>
    <td align="center" valign="top" width="50%">
      <img src="img/sensor.jpg" width="400" alt="Larus sensor"><br>
      <b>Sensor</b> – IMU, pressure sensors and GNSS
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="img/sensor_dgnss.jpg" width="400" alt="Larus D-GNSS sensor"><br>
      <b>D-GNSS sensor</b> – satellite compass
    </td>
    <td align="center" valign="top">
      <img src="img/magnetometer.jpg" width="400" alt="External magnetometer"><br>
      <b>External magnetometer</b> – away from disturbances
    </td>
  </tr>
</table>

**The sensor provides** precise position and velocity (GNSS) · attitude and true heading, optionally from D-GNSS ·
ultra-fast GNSS/INS variometer · real-time wind and air density · automatic 3D compass calibration with a worldwide
magnetic model · 100 Hz data logger on micro-SD, also for UAV and test flights.

> [!NOTE]
> **A new sensor firmware release is coming soon.** Highlights since release 0.7.6:
> - **New navigation core** – attitude and variometer from an inertial navigation filter: more precise attitude, a faster and cleaner vario
> - **u-blox ZED-X20D** tri-band dual-antenna receiver, D-GNSS antennas in any geometry (e.g. one antenna in the fin)
> - **GNSS outage fallback** – if the GNSS fails in flight, a GNSS-free AHRS and the pressure variometer take over
> - **Smooth wind display** – no more jumps when entering or leaving a thermal
> - **Air density and static pressure error** learned in flight
> - **Compass calibration** – external magnetometer fully supported, implausible calibrations rejected
> - **WLAN companion** – web interface, log download and a WLAN ↔ CAN bridge, Bluetooth fallback
> - **Robust logging** – log format LRSX V2, crash reports, more reliable SD card handling

### Repositories

| | Hardware | Software |
|---|---|---|
| **Sensor** | [hw_sensor](https://github.com/larus-breeze/hw_sensor) | [sw_sensor](https://github.com/larus-breeze/sw_sensor) (firmware), [sw_algorithms_lib](https://github.com/larus-breeze/sw_algorithms_lib) (navigation algorithms) |
| **Display** | | [sw_frontend_rs](https://github.com/larus-breeze/sw_frontend_rs) (Rust) |
| **External magnetometer** | | [sw_magnetometer_RM3100](https://github.com/larus-breeze/sw_magnetometer_RM3100) |
| **Tools** | | [sw_tools](https://github.com/larus-breeze/sw_tools) – flight log analyzer, software-in-the-loop simulator, converters |
| **Documentation** | | [doc_larus](https://github.com/larus-breeze/doc_larus) – start here: system description, CAN and NMEA specification, log format |

**Contributing:** see [CONTRIBUTING.md](https://github.com/larus-breeze/.github/blob/main/CONTRIBUTING.md).

<sub>Logo: Ludovic Péron, CC BY-SA 3.0</sub>
