# ADTi 45MAX V1 Firmware

Firmware releases, flashing (upgrade) instructions, and protocol notes for
the ADTi 45MAX V1 mapping camera.

## Current firmware

| Version | File | Download | Notes |
|---|---|---|---|
| V1.0.1 | `45MAX_V1_v1.0.1.bin` | [45MAX V1 Firmware V1.0.1](../../releases/tag/firmware-v1.0.1) | Release notes to be confirmed by ADTi R&D. |

> Only flash firmware that matches your camera model. Flashing firmware for
> a different model may stop the camera from working.

## How to flash / upgrade

Flashing tool and step-by-step method for this model are **to be confirmed
by ADTi R&D**. ADTi Camera Assistant 1.0.1 does not list the 45MAX V1 as a
supported model, so do not assume the 26S V3 upgrade flow applies.

General precautions for any firmware upgrade:

1. Power the camera from a clean 12–28 V DC supply within its rated range.
2. Do not disconnect power or USB during the update.
3. After the update, restart the camera and confirm the new firmware
   version number before flight.

## Protocol notes

- **Trigger** — See `../guides/flight-controller-connection.md` for
  flight-controller connection and trigger parameters.
- **Geotagging** — Direct geotagging with a Pixhawk flight controller
  requires the separate ADTi POS & CTRL module on this model.
- **Ground station** — See `../guides/qgroundcontrol.md` and
  `../guides/mission-planner.md`.
- **Software** — See `../software/README.md`.

## Version history

| Version | Date | Changes |
|---|---|---|
| V1.0.1 | To be confirmed | To be confirmed by ADTi R&D. |
