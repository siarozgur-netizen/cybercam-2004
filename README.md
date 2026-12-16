<div align="center">

# CyberCam 2004

### A pocket camera with an early-web point of view

![ESP32-S3](https://img.shields.io/badge/Controller-ESP32--S3-0ea5e9?style=for-the-badge&logo=espressif&logoColor=white)
![Camera](https://img.shields.io/badge/Sensor-OV2640-7c3aed?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Prototype%20In%20Progress-f59e0b?style=for-the-badge)

**Small screen · lo-fi image modes · camera-first interaction**

</div>

---

![CyberCam image pipeline](docs/images/cybercam-pipeline.svg)

> The image pipeline shows planned firmware stages.

## The idea

CyberCam 2004 is a compact digital-camera concept inspired by the look and feel of early consumer webcams. The project prioritizes a distinctive photographic character over a conventional high-resolution camera experience.

The planned platform pairs an ESP32-S3 with an OV2640 camera and a small ST7789 IPS display. Image modes such as pixelated or ASCII-inspired rendering are part of the design exploration; they are not presented as completed firmware features yet.

## Image pipeline

~~~mermaid
flowchart LR
    A["OV2640 camera"] --> B["ESP32-S3"]
    B --> C["Capture and image effects"]
    C --> D["ST7789 preview"]
    C --> E["Photo output"]
~~~

## Hardware direction

| Part | Role |
| --- | --- |
| ESP32-S3, N16R8 considered | Main controller and image processing |
| OV2640 | Camera sensor |
| 1.6-inch ST7789 IPS | Framing, preview, and interface |
| USB data cable | Development and power during prototyping |

The selected modules and memory configuration will be recorded more precisely as the firmware bring-up is completed.

## Design goals

- Make the camera feel like a small early-2000s digital device.
- Keep the interface centered on taking and reviewing photos.
- Explore expressive low-resolution effects.
- Use a compact screen and embedded hardware.
- Keep optional ideas, such as flash or motion wake, separate from the core camera path.

## Current status

**Prototype bring-up.** The camera and display platform has been selected. Firmware setup and reliable camera/display integration are the next engineering steps.

## Roadmap

- [ ] Bring up the ESP32-S3 board and document the build environment.
- [ ] Capture and preview a stable frame from the OV2640.
- [ ] Add a minimal photo capture/review flow.
- [ ] Explore pixel, dither, and ASCII-inspired image treatments.
- [ ] Measure memory use and frame performance for each effect.
- [ ] Add sample photos and a short demo once output is repeatable.

## Repository structure

Planned directories include firmware, image-processing experiments, hardware notes, and sample output. Code and results will be added as they are verified on the target board.

## Engineering notes

- [Hardware and firmware plan](docs/hardware-and-firmware-plan.md): component record, image pipeline, bring-up milestones, and open engineering questions.

## About

A personal camera project combining embedded development, image processing, and a deliberately nostalgic visual direction.
