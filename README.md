# sEMG-Based Prosthetic Hand Control System — Phase 1

Hardware and software for acquiring **surface electromyography (sEMG)** signals from the forearm. This is Phase 1 of our final-year project at the Department of Electrical and Electronic Engineering, University of Peradeniya.

> **Status:** Phase 1 is complete: the acquisition hardware and software (this repository), plus an offline gesture-classification pipeline developed as part of our ongoing research. Details of the pipeline will be released after publication.

[![Live sEMG acquisition: click to watch the full demo on YouTube](docs/images/demo.gif)](https://youtu.be/4vYYio9K15M)

▶️ **[Watch the full demo video on YouTube](https://youtu.be/4vYYio9K15M)**

---

## Overview

The long-term goal is a wearable, multi-channel sEMG band that decodes hand gestures from forearm muscle activity to drive a prosthetic or robotic hand. Phase 1 has two parallel parts:

1. **Signal acquisition (hardware + software):** electrodes → analog front end → DAQ → real-time visualisation
2. **Gesture classification (research):** a processing and classification pipeline developed on a public benchmark dataset

![System block diagram](docs/images/system_block_diagram.png)

| Component | Description |
|---|---|
| **Analog front end** | AD620 instrumentation amplifier, 2nd-order Sallen-Key high-pass and low-pass filters (TL074), a final gain stage and a driven-reference (DRL) circuit |
| **Power supply** | ±5 V rails from a single 12 V battery (LM7805, ICL7660, LM7905) |
| **Acquisition software** | Standalone GUI for the NI USB-6009: real-time plotting, RMS monitoring, 50/60 Hz notch filter, CSV recording |
| **Prototypes** | Three hardware revisions; the current version is a 2-channel AFE, designed toward an 8-channel wearable |

## Key specifications

| Parameter | Value |
|---|---|
| Passband | 20.3 Hz – 440 Hz (2nd-order Butterworth, Q ≈ 0.7, both ends) |
| Overall gain | ≈ 554 (≈ 55 dB) |
| Supply | ±5 V from a single 12 V battery |
| Channels (current prototype) | 2 (hardware) / 3 (software) |
| DAQ | NI USB-6009 |

## Repository structure

```
hardware/
  afe/        analog front end: signal path and design calculations
  power/      ±5 V power supply: architecture and design reasoning
software/     acquisition and visualisation GUI (features; source to be added)
docs/
  images/     photos, block diagrams, screenshots
```

*The gesture-classification code is not included yet (research in progress; see below).*

## Analog front end

![AFE signal path](docs/images/afe_block_diagram.png)

Design details and calculations: [hardware/afe](hardware/afe/README.md)

## Power supply

<p align="center">
  <img src="docs/images/power_supply.png" alt="Power supply schematic" width="500">
</p>

Design details: [hardware/power](hardware/power/README.md)

## Acquisition software

![Acquisition GUI](docs/images/gui_screenshot.png)

Features: [software](software/README.md)

## Prototype evolution

| Version 1 | Version 2 | Version 3 |
|---|---|---|
| ![V1](docs/images/prototype_v1.png) | ![V2](docs/images/prototype_v2.png) | ![V3](docs/images/prototype_v3.png) |

## Testing and results

The prototype was tested with surface electrodes on the forearm, and the signal was streamed to the acquisition GUI in real time.

![Test setup](docs/images/test_setup.png)

It picks up physiologically responsive sEMG. Signal amplitude and RMS rise clearly from rest to voluntary contraction.

![Rest vs contraction](docs/images/rest_vs_contraction.png)

## Gesture classification pipeline (research)

Alongside the hardware, we built a gesture-classification pipeline that recognises hand gestures from multi-channel forearm sEMG. It was developed and evaluated offline on a public multi-subject sEMG benchmark dataset, using an 8-channel configuration that matches the target wearable.

```
sEMG windows → pre-processing → feature extraction → classification → post-processing → gesture
```

- Recognises a set of functional hand gestures plus rest
- Designed with **real-time use in mind**: low inference latency and a small model footprint, aimed at embedded hardware
- Includes a short per-user calibration step, for practical use with a wearable band

> 🔬 **This is active research.** The methods, the comparisons and the results are being prepared for publication, so the code and the details are not included in this repository yet. They will be added after publication.

## Roadmap

- [x] Analog front end design and prototyping (3 revisions)
- [x] Battery-powered ±5 V supply
- [x] Real-time acquisition and visualisation software
- [x] Offline gesture-classification pipeline on a benchmark dataset *(research)*
- [ ] Multi-channel PCB (8 channels)
- [ ] Wearable band integration
- [ ] Running the classification pipeline in real time on our own hardware
- [ ] Publication and release of the pipeline

## Team

Group 24, Department of Electrical and Electronic Engineering, University of Peradeniya

- H.A.O.I.A. Hettiarachchi
- R.M.K.T. Ratnayake
- S.S. Vitharana

**Supervisors:** Dr. Ruwan Ranaweera, Dr. Nalin Harischandra, Prof. Vajira Weerasinghe

## Safety note

This is a research prototype and is **not a medical device**. Only run electrodes attached to a person from battery power, never from mains-connected equipment.

## License

See [LICENSE](LICENSE).
