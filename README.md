# Team FATEN: RoboCupJunior Rescue Line Robot (2026)

<img src="images/faten.png" alt="Team FATEN logo" height="80">

Firmware, vision, AI training pipeline, and electronics for team **FATEN**'s [RoboCupJunior Rescue Line](https://junior.robocup.org/rescue/) robot. The robot follows a line course, handles gaps, obstacles, intersections, and ramps, then enters an evacuation zone where it detects, grabs, and carries victims using an onboard YOLOv8n model (formerly MobileNet-SSD-v2-Lite).

We took this robot to RoboCup 2026 in Incheon (Rescue Line, 10th of 27 teams). With earlier robots, Team FATEN won the RoboCupJunior USA Rescue Line title in 2023, 2024, and 2025.

**🌐 Team website:** [faten-1tdj.vercel.app](https://faten-1tdj.vercel.app/en/index.html)

<p align="center">
  <img src="images/robot.jpg" alt="Team FATEN's 2026 Rescue Line robot on a Rescue Line field" width="520">
</p>

## Key features

- **Slope-aware driving.** The IMU's tilt picks the PID gains (flat, nose up, nose down, side slope). On a slope, the controller shifts power between the front and rear wheels and takes power off the upper-side wheels, so the robot drives straight and turns consistently on ramps and flat ground. Turns on a slope also scale drive and braking by tilt direction to counter sliding. Code: [Drive.cpp](teensy/STS-imuMerge/src/actions/Drive.cpp)
- **Quantized victim detection on the K230D.** One Docker pipeline takes YOLOv8n from dataset to a post-training-quantized kmodel and simulates it on the PC before deploying. A "recall = 0" result turned out to be the nncase 2.9.0 simulator mis-running YOLOv8's DFL box head, not the model. The remaining 8-bit problem, every detection getting the same confidence score, goes away with 16-bit activations, which match the float model's box accuracy (IoU 0.80). See the [PTQ comparison](Docs/k526_PTQ_model_compare.html) and the [diagnosis report](k230-final-train/docs/diagnosis-reports/YOLOV8_K230_QUANT_DIAGNOSIS.md).
- **Infrared camera for victim detection.** The K230D camera captures grayscale with exposure and gain locked at the sensor, instead of a visible-light camera that keeps auto-adjusting under the arena's LEDs.
- **One servo bus for all four wheels.** The four STS3032 wheel servos share a half-duplex serial bus at 1 Mbps through a 74HCT126 buffer. Driver: [yacheSTS](teensy/STS-imuMerge/src/drivers/yacheSTS.cpp)
- **Custom touch sensors:** a front bumper and two conductivity probes.

## How the robot works

One microcontroller (Teensy 4.1) runs the control loop. Two co-processors handle the camera data, so the control loop stays fast and deterministic.

```mermaid
flowchart LR
    subgraph IN["Inputs: co-processors and sensors"]
        direction TB
        XIAO["📷 XIAO ESP32-S3<br/>camera vision:<br/>line, green, red, silver, gap"]
        K230["🧠 K230D Zero<br/>YOLOv8n victim/colour<br/>bounding boxes"]
        IMU["🧭 MPU6050 IMU"]
        TOF["📏 VL53L7CX ToF"]
        TCH["👆 Touch bumpers"]
    end
    subgraph T["Teensy 4.1: the conductor"]
        direction TB
        RX["sensors/: raw byte transport"]
        PROC["processing/: decode · filter · fuse"]
        SM["state_machine/: pick a behaviour"]
        ACT["actions/: PID, turn, forward, arm"]
        RX --> PROC --> SM --> ACT
    end
    subgraph OUT["Outputs"]
        direction TB
        MOT["⚙️ 4× STS3032 wheels"]
        ARM["🦾 KRS arm / gripper"]
    end
    XIAO -- "UART @ 4 Mbps" --> RX
    K230 -- "UART @ 115200" --> RX
    IMU -- "I²C" --> RX
    TOF -- "I²C" --> RX
    TCH -- "GPIO" --> RX
    ACT -- "STS bus @ 1 Mbps" --> MOT
    ACT -- "ICS bus" --> ARM
```

The Teensy firmware is a 5-layer architecture (`drivers → sensors → processing → state_machine/actions`) where calls only flow downward, with one file pair per state-machine state (`LINE_Follow`, `LINE_Gap`, `LINE_Obstacle`, `EVAC_Entry`, `EVAC_SearchDeploy`, `EVAC_Exit`, …). See [teensy/STS-imuMerge/README.md](teensy/STS-imuMerge/README.md) and the interactive [system map](Docs/architecture.html) for the full picture.

## Hardware

| Part | Role |
|---|---|
| Teensy 4.1 | Main controller: sensor fusion, state machine, motion control |
| Seeed XIAO ESP32-S3 Sense | Line-camera co-processor: line position, green/red markers, silver tape, gap detection |
| Sipeed CanMV K230D Zero | AI co-processor: YOLOv8n victim / colour detection (kmodel via nncase) |
| MPU6050 | IMU: pitch, roll, yaw |
| Pololu VL53L7CX | Multizone ToF: walls and obstacle distance |
| 4× Feetech STS3032 | Serial-bus wheel servos (1 Mbps) |
| Kondo KRS servos & Hitech HS45HB | Victim arm and grippers |
| Custom PCBs (EasyEDA) | Power distribution, adapters, breakouts (see [electronics/](electronics/)) |

The custom PCBs form a stacked electronics module. The map below shows how the boards connect:

![FATEN electronics map](images/FATEN%20electronics%20map.png)

## Repository layout

| Directory | Contents |
|---|---|
| [teensy/](teensy/) | Teensy 4.1 firmware. **`STS-imuMerge/` is the competition firmware**; other folders are hardware bring-up tests (IMU, STS servos, touch) |
| [xiaoesp/](xiaoesp/) | XIAO ESP32-S3 camera firmware (`XIAOdev/`) + Web Serial debug viewer (`esp32_camera_viewer.html`) |
| [k230-final-train/](k230-final-train/) | **Current** YOLOv8n training pipeline: dataset → train → ONNX → kmodel → simulate → compare → deploy, all in Docker, one script per step |
| [k230-inference/](k230-inference/) | MicroPython code that runs on the K230D (CanMV): live detection, UART protocol to the Teensy |
| [k230/](k230/) | Legacy training pipeline + datasets (superseded by `k230-final-train/`) |
| [electronics/](electronics/) | EasyEDA projects, 3D exports, KiCad archive |
| [Docs/](Docs/) | Interactive HTML docs (open in a browser, see below) |
| [dev-tools/](dev-tools/) | Flashing images, servo manager, drivers, terminal tools |

## Documentation

The `Docs/` folder holds self-contained HTML documents (open locally in any browser):

- [architecture.html](Docs/architecture.html): full system map (co-processors, 5-layer firmware, state machine, PID)
- [APIs.html](Docs/APIs.html): inter-board protocols and APIs
- [hardware530_design_upgrade.html](Docs/hardware530_design_upgrade.html), [hardware530_parts_upgrade.html](Docs/hardware530_parts_upgrade.html): hardware upgrade notes
- [k526_PTQ_model_compare.html](Docs/k526_PTQ_model_compare.html): kmodel post-training quantization comparison

Each firmware layer also documents itself: every `src/<layer>/` folder has its own `README.md` with that layer's rules.

## Building and running

### Teensy firmware

Requires [Teensyduino](https://www.pjrc.com/teensy/teensyduino.html) (Arduino IDE or `arduino-cli` with the `teensy:avr` core):

```powershell
cd teensy/STS-imuMerge
arduino-cli compile --fqbn "teensy:avr:teensy41:usb=serial,speed=600,opt=o2std,keys=en-us" --build-path build .
```

### XIAO camera firmware

Build profile is pinned in [sketch.yaml](xiaoesp/XIAOdev/sketch.yaml) (esp32 core 3.3.7):

```powershell
cd xiaoesp/XIAOdev
arduino-cli compile --profile xiaoesp32s3
```

### K230D AI co-processor

1. Flash the CanMV MicroPython image (`CanMV_K230D_Zero_micropython_v1.5-legacy … nncase_v2.9.0`). The image file is not stored in this repo.
2. Copy the contents of [k230-inference/](k230-inference/) plus your `.kmodel` to the device SD card

### Training a new model

Fully reproducible in Docker. Annotated dataset in, deployable `.kmodel` out:

```powershell
cd k230-final-train
.\competition_run.ps1 -Name victim_v2 -Epochs 100
```

See [k230-final-train/README.md](k230-final-train/README.md) for the step-by-step scripts and the PTQ search/compare workflow. Note: kmodels must be converted with **nncase 2.9.0-compatible tooling** to match the flashed CanMV firmware.

## Acknowledgements

### Sponsors

Team FATEN thanks the sponsors who made this robot possible:

<p>
  <a href="https://easyeda.com/"><img src="images/easyeda.png" alt="EasyEDA" height="48"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://jlcpcb.com/"><img src="images/jlcpcb.png" alt="JLCPCB" height="48"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://keeppower.com/"><img src="images/keeppower.png" alt="Keeppower" height="48"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://hitecrcd.com/"><img src="images/hitec.webp" alt="Hitec" height="48"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.pololu.com/"><img src="images/pololu.png" alt="Pololu" height="48"></a>
</p>

- **[EasyEDA](https://easyeda.com/) & [JLCPCB](https://jlcpcb.com/)**: provided the PCB design software and board fabrication credit; the integrated design-to-manufacture workflow carried our boards smoothly from schematic to delivered PCB.
- **[Keeppower](https://keeppower.com/)**: supplied high-spec protected batteries, with the protection circuit custom-designed for our robot, and covered most of the battery and shipping costs.
- **[Hitec](https://hitecrcd.com/)**: provided motors for the robot arm along with battery chargers and maintenance jigs; their high-spec LiFePO4 balance charger kept our batteries reliably charged throughout the competition.
- **[Pololu](https://www.pololu.com/)**: supported the team's sensor hardware, including the VL53L7CX multizone time-of-flight sensor the robot uses for wall and obstacle detection.

More photos from the competition are in our [Google Drive folder](https://drive.google.com/drive/folders/1ek6edaTA_Ugfu6BttLYHi5sbRvwh5g2C).

### Institutions

Our team members represent:

<p>
  <a href="https://www.nyu.edu/"><img src="images/nyu-logo.png" alt="New York University" height="48"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.columbia.edu/"><img src="images/columbia-logo.jpg" alt="Columbia University" height="48"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.chalmers.se/en/"><img src="images/chalmers-logo.png" alt="Chalmers University of Technology" height="48"></a>
</p>

### Open source

This robot builds on Ultralytics YOLOv8, nncase, CanMV, Teensyduino, and the Arduino ESP32 core.

## License

This project is licensed under the **Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)**. See [LICENSE](LICENSE) for details.

In short: you're welcome to study this project, learn from it, and build your own work on top of it, as long as you credit team FATEN (a link back to this repository) and don't use it for commercial purposes. Please don't just lift the code wholesale.

Third-party components (YOLOv8, nncase, CanMV, Teensyduino, the Arduino ESP32 core, etc.) remain under their own licenses.
