# ORCA Dexterous Hand

A tendon-driven robotic hand with STS3215 actuation, an English control desk and camera-based finger following.

![The tendon-routed hand beside the assembled STS3215-driven system.](docs/media/orca-cover.webp)

I adapted the open-source ORCA Hand v2 platform, assembled the printed hand and tendon drive, and integrated the servo hardware with desktop control and visual following. The build uses 17 Feetech STS3215 servos: 16 for the fingers and one for the wrist.

## Demo

The recording shows the hand opening, closing into a fist and opening again beside the camera preview. The excerpt plays at its original speed.

![The robotic hand follows an open-close movement beside the live camera preview.](docs/media/orca-tracking-demo.gif)

## Building the tendon drive

I redesigned the tendon spools for the STS3215 mounting pattern and adjusted their exit angle. I then routed the tendons through the printed finger joints, fitted the digits to the palm and installed the servo bank below the hand.

| Finger assembly | Servo bank |
| --- | --- |
| ![Four finger assemblies with their tendons threaded.](docs/media/orca-fingers.webp) | ![Servos and spools installed in the printed frame.](docs/media/orca-servos.webp) |
| Printed links, fingertip covers and tendon routing. | The motors wind the tendons to move the joints. |

The mechanical work includes the V1000 right-hand build, N-B mounting parts, printed components and actuator adaptation. The repository contains the print project, bill of materials and assembly records.

## Controlling the hand

I brought joint control, endpoint calibration, encoder readouts, saved poses and motion sequences into one desktop application. Camera following and Rock Paper Scissors use the same hand configuration.

![The English control desk with joint targets, measured positions, saved poses and motion sequences.](docs/media/orca-desktop.webp)

```mermaid
flowchart LR
    Camera[Camera] --> Tracking[ORCA tracking and retargeting]
    Tracking --> Desk[Calibrated joint targets]
    Manual[Joint sliders and saved poses] --> Desk
    Desk --> Bus[Serial bus]
    Bus --> Hand[STS3215 tendon drive]
    Hand -->|Encoder feedback| Desk
```

Visual following uses the upstream ORCA tracker and RMSprop URDF retargeter. I integrated their finger targets with this hand's calibrated motor ranges, smoothing and stale-frame handling. Following is explicitly enabled from the interface, and the wrist remains under manual control.

The current build demonstrates joint motion, pose replay and camera interaction on the bench. Physical clearance validation for the optional collision gate remains ongoing. See the [vision guide](software/orca_core/docs/vision.md) for the current configuration and validation details.

## Run on Windows

Install Git and Miniconda or Anaconda, then run these commands in Anaconda Prompt.

```bat
git clone https://github.com/AzBuildDev/ORCA-Hand-v2-Project.git
cd ORCA-Hand-v2-Project\software\orca_core
conda env create -f environment.yml
conda activate robot_project
python scripts/configure_environment.py
python -m pip check
python scripts/check_checkout.py
python -X utf8 -m orca_core.launcher --help
```

To operate the hand, launch `start_orca.bat` from `software/orca_core`. Startup attempts a serial connection and may move to the selected connection pose. The stored limits and poses belong to this assembly; calibrate another hand before using them.

Camera tracking has a separate setup step. Follow the [control software README](software/orca_core/README.md#camera-tracking-and-the-game) to install its pinned runtime and models.

## Explore the project

| Material | Location |
| --- | --- |
| Desktop application and motor control | [software/orca_core](software/orca_core) |
| Right-hand configuration and calibration | [configs/sts3215-right](software/orca_core/configs/sts3215-right) |
| Desktop operation guide | [desktop-guide.md](software/orca_core/docs/desktop-guide.md) |
| Software architecture and data ownership | [code-guide.md](software/orca_core/docs/code-guide.md) |
| Print project | [ORCA_v1000_NB_Right_P1S.3mf](hardware/3d_print/ORCA_v1000_NB_Right_P1S.3mf) |
| Bill of materials | [hardware/bom](hardware/bom) |
| Assembly guide | [docs/tutorial.md](docs/tutorial.md) |
| Final course report | [Report.docx](Report.docx) |

The desktop source is embedded in this repository. To retrieve the pinned hardware and official software reference repositories as well, run `git submodule update --init --recursive`.

## Sources and credits

This is a BNBU Introduction to Robotics course project built on ORCA Hand v2. It includes the STS3215 adaptation, physical assembly, calibration and integrated control work described above.

The hardware and software build on [ORCA Hand](https://github.com/orcahand), [N-B Studio's ORCA Core](https://github.com/N-B-Studio/orca_core) and the Feetech adaptation listed in the source records. The desktop also retains an ORCA UI reference license. Attribution and licensing details are recorded in [sources.json](sources.json), [docs/sources.md](docs/sources.md), the [ORCA Core MIT license](software/orca_core/LICENSE) and the [ORCA UI reference license](docs/references/LICENSE-orca-ui.txt).
