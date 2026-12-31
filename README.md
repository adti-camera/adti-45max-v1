# ADTi 45MP 45MAX V1 Surveyor Mapping Camera

The ADTi 45MAX V1 is an ADTi self-developed 45 MP full-frame camera module using a Sony IMX366 back-illuminated sensor with a Socionext Milbeaut imaging processor. ADTi can open the SDK control protocol to users. It uses customized surveying/mapping lenses and a customized mechanical global intermirror shutter. ADTi recommends a shutter interval of 1.0 s per capture.

## Highlights

- Full-frame Sony IMX366 back-illuminated CMOS sensor, 44.7 MP
- Mechanical shutter with fixed-focus lenses (21 / 35 / 50 mm, f/5.6)
- Built-in multi-interface hot shoe output for PPK
- Direct geotagging with Pixhawk — requires the ADTi POS & CTRL unit (purchased separately)
- Ethernet port for live video stream
- Full aluminum structure

## Key data

| Item | Value |
| --- | --- |
| Power | 12–28 V DC |
| Dimensions | 72 × 68 × 106 mm |
| Weight | 270 g with 21 mm lens; 180 g listed for 40/56 mm lenses (lens options on page are 21/35/50 mm — confirm) |

Full data: [Camera specifications](specifications/adti-45max-v1-specifications.md)

## Trigger and parameter settings

- PWM triggering directly from the flight controller
- GPIO triggering directly from the flight controller
- MAVLink control and triggering via serial connection to the flight controller

Set parameters with ADTi Camera Assistant, or in QGroundControl via the POS/CONTROL module.

## Documentation

| Task | Resource |
| --- | --- |
| Compare lens options and check electrical data | [Camera specifications](specifications/adti-45max-v1-specifications.md) |
| Connect to ArduPilot / PX4 and set trigger parameters | [Flight controller connection guide](guides/flight-controller-connection.md) |
| Set camera parameters and view video in QGroundControl | [QGroundControl guide](guides/qgroundcontrol.md) |
| Configure trigger parameters in Mission Planner | [Mission Planner guide](guides/mission-planner.md) |
| Desktop software introduction | [Camera Assistant](software/README.md) |

## Official product page

Product information, options and purchasing are maintained on the
ADTi website: [ADTi 45MP 45MAX V1 Surveyor Mapping Camera](https://www.adti.camera/products/adti-45mp-45pro-v1-surveyor-drone-mapping-cameras)

## Power warning

Power the camera from a clean 12–28 V DC supply; do not exceed the
rated range. Avoid noisy, unregulated wall AC-DC adapters; use a
low-noise supply or the aircraft power system.

[Documentation history](CHANGELOG.md)

- [Firmware](firmware/README.md) — Current firmware version, flashing
  instructions, protocol notes, and download.
