# CyberCam 2004 — Hardware and Firmware Plan

## Product direction

CyberCam is a compact, photo-first camera with a visual style inspired by early consumer webcams. The goal is a distinctive low-resolution image character and a simple camera interaction, rather than a general-purpose high-resolution camera.

## Hardware record

| Part | Role | Status in project notes |
| --- | --- | --- |
| ESP32-S3, N16R8 considered | Main controller and image processing | Board family selected for exploration; exact module to record |
| OV2640 | Image sensor | Planned camera module |
| 1.6-inch ST7789 IPS display | Framing and preview | Display module ordered |
| USB data cable | Development connection | Needed for board bring-up |
| Flash | Optional illumination | Idea only; electrical design not selected |
| Motion sensor | Optional wake behavior | Idea only; not part of the initial camera path |

## Data path

~~~mermaid
flowchart LR
    A["OV2640 frame"] --> B["ESP32-S3 capture"]
    B --> C["Preview buffer"]
    C --> D["ST7789 display"]
    B --> E["Effect experiments"]
    E --> F["Saved image output"]
~~~

Storage format and save destination are still to be selected.

## Firmware milestones

### 1. Board and display bring-up
- Record the exact ESP32-S3 module and pinout.
- Build a minimal firmware image.
- Confirm a stable ST7789 test pattern and document display orientation.

### 2. Camera bring-up
- Confirm the camera module pin mapping and supported capture mode.
- Capture a frame and measure frame size, memory use, and capture latency.
- Show a stable preview before adding effects.

### 3. Capture and review
- Implement a simple shutter interaction.
- Decide how images are saved and transferred.
- Add a capture/review flow with clear failure feedback.

### 4. Visual treatments
- Compare pixel reduction, dithering, and ASCII-inspired rendering.
- Record frame rate and memory cost for each mode.
- Keep the unfiltered capture path available for comparison.

## Engineering questions

- Which exact ESP32-S3 board and camera connector are being used?
- Does the selected module expose sufficient PSRAM for the intended frame format?
- What image size and frame rate can be sustained?
- Will photos be stored in flash, on removable storage, or transferred over USB/Wi-Fi?
- Which display library and camera driver versions are used?

## Current status

The camera and display direction is established, and the display was ordered. Reliable camera capture, preview, storage, and image effects still need implementation and measured results.
