# VR-Labyrinth

VR-Labyrinth is a virtual reality game that uses non-Euclidean spatial design to enable continuous exploration within a finite physical play space without controller-based locomotion. The virtual environment dynamically reconfigures through position-dependent triggers that control the activation of rooms and pathways. Controllers serve as interactive virtual objects used to complete in-game challenges.

## Technical Demonstration

The following videos demonstrate the non-Euclidean spatial mechanics implemented in the project.

<table>
  <tr>
    <td><img src="videos/video1.webp" width="400"></td>
    <td><img src="videos/video2.webp" width="400"></td>
  </tr>
  <tr>
    <td><img src="videos/video3.webp" width="400"></td>
    <td><img src="videos/video4.webp" width="400"></td>
  </tr>
</table>

## Features

- Non-Euclidean spatial design within a finite physical play space.
- Dynamic room and pathway reconfiguration using collision-based triggers.
- Physical walking without controller-based locomotion.
- Interactive virtual objects and controller transformations.
- VR headset and desktop simulation support.

## Requirements

### Hardware

- Meta Quest 2 headset and controllers
- Table (50 × 75 × 100 cm)
- 4 × 4 m physical play space
- VR-compatible PC

### Software

- Unity Editor
- Meta Quest Link
- Oculus XR Plugin
- OpenXR Plugin
- XR Interaction Toolkit
- XR Plugin Management

## Setup

### 1. Physical Play Space

- Determine the starting side of the play space.
- Place the table in the left corner with its 100 cm edge facing the front.
- Place the right controller on the table.
- Position the player to the right of the table.

Ensure that the physical play space is clear of unintended obstacles and correctly aligned with the virtual environment.

### 2. Unity Project

Clone or download this repository and open the project through Unity Hub.

Open the Package Manager and select **Unity Registry**. Ensure that the following packages are installed:

- Oculus XR Plugin
- OpenXR Plugin
- XR Interaction Toolkit
- XR Plugin Management

Under the XR Interaction Toolkit package, navigate to **Samples** and import:

- Starter Assets
- XR Device Simulator

### 3. VR Headset

Install the Meta Quest Link application on the computer and connect the headset using a Quest Link cable or Air Link. A wired connection is recommended to reduce latency.

### 4. Player Configuration

The project supports two interaction modes:

| Mode | XR Origin (XR Rig) | XR Device Simulator |
|---|---|---|
| VR headset | Active | Inactive |
| Desktop simulation (WASD) | Active | Active |

Under `XR Origin (XR Rig)/Camera Offset`, configure the following GameObjects:

| GameObject | Initial State |
|---|---|
| Left Controller | Inactive |
| Right Controller | Active |
| Right Controller/CrystalBall | Inactive |
| Right Controller/Cylinderhand | Inactive |

GameObjects can be activated or deactivated using the checkbox next to their name in the Unity Inspector.

### 5. Environment Configuration

Configure the initial activation states of the GameObjects according to the following hierarchy. Unlisted child objects should remain active. `Everything` refers to all immediate child objects under the corresponding parent.

```text
SciFi Map (active)
├── Roof (active)
├── Origin (active)
├── Fourth room (active)
│   └── Everything (inactive)
├── Third room (active)
│   └── Everything (inactive)
├── Second room (active)
│   └── Everything (inactive)
└── First room (active)
    └── Everything (inactive)

SciFi to Dungeon (inactive)
└── Everything (active)

SciFi to Dungeon (1) (inactive)
└── Everything (active)

Dungeon Map (active)
├── Defualt (active)
│   ├── Floor (active)
│   │   └── Everything (inactive)
│   ├── Wall (active)
│   │   └── Everything (inactive)
│   └── Roof (active)
│       └── Everything (inactive)
├── Individual (active)
│   └── Everything (inactive)
├── Origin (active)
│   └── Everything (inactive)
└── Area 1 (inactive)
```

Once the configuration is complete, enter Play Mode in the Unity Editor.

## Project Structure

| Directory | Description |
|---|---|
| `Assets/` | Game assets, scenes, models, and implementation files. |
| `Assets/Scripts/` | Scripts implementing spatial reconfiguration, triggers, and object interactions. |
| `Assets/WASD Player/` | Files supporting desktop simulation. |
| `Packages/` | Unity package dependencies. |
| `ProjectSettings/` | Unity project configuration. |

## Authors

- Chan Zean Yang
- Ku Zheng Yan
- Lo Wen An
- Ching Yaw Yu
- Conyll Forbes
- Reona Nakagawa

## Acknowledgements

The project incorporates resources from the following projects and asset creators:

- [Sebastian Lague — Portals](https://github.com/SebLague/Portals)
- [karboosx — Sci-Fi Styled Modular Pack](https://assetstore.unity.com/packages/3d/environments/sci-fi/sci-fi-styled-modular-pack-82913)
- [Ryan Zehm — Stylized Earth](https://assetstore.unity.com/packages/3d/environments/landscapes/stylized-earth-94673)
- [JustCreate — Low Poly Dungeons Lite](https://assetstore.unity.com/packages/3d/environments/dungeons/low-poly-dungeons-lite-177937)
