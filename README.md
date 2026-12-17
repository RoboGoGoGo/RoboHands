# Awesome Robot Hands and Dexterous Manipulation

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robohands/).

A curated guide to robot hands, grippers, hand models, retargeting, dexterous manipulation and supporting data-collection tools.

**26 curated projects and resources.** Source review: **2026-12-17**. Read the [project reviews and findings](reviews/2026-12-17.md), with [exact source revisions](reviews/sources.json). See the [research expansion](reviews/2026-12-17-round-2.md) for additional project reviews.

Entries distinguish manufacturing designs, device APIs, simulation models, learning code and grasp datasets. A simulation model is not a buildable hand, and a hand tracker is not a complete robot controller. Complete robot platforms belong in RoboHardware; general collection systems belong in RoboTeleop.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [Device APIs and purchased hand interfaces](#device-apis-and-purchased-hand-interfaces)
- [Retargeting and motion collection](#retargeting-and-motion-collection)
- [Simulation models and learning implementations](#simulation-models-and-learning-implementations)
- [Hardware and data with restricted or conflicting terms](#hardware-and-data-with-restricted-or-conflicting-terms)
- [Historical gripper interfaces](#historical-gripper-interfaces)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## Device APIs and purchased hand interfaces

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Ability Hand API](https://github.com/psyonicinc/ability-hand-api) | PSYONIC device protocol documentation, language wrappers and simulator examples. | API and URDF examples for purchased hardware; transport modes, power/wiring and simulator joint limits require verification. [MIT code](https://github.com/psyonicinc/ability-hand-api/blob/26ca07956df2caa471b935b6dafd2ced40c887a8/LICENSE). |
| [Allegro Hand ROS v4](https://github.com/simlabrobotics/allegro_hand_ros_v4) | ROS controller interface for Allegro Hand v4 using CAN-connected actuators. | Legacy ROS Kinetic workflow; API code does not provide manufacturing rights or establish support for newer ROS releases. [BSD code](https://github.com/simlabrobotics/allegro_hand_ros_v4/blob/b19b18ea130c4fbe343f2c178eec6cb55186a4ac/LICENSE). |
| [Allegro Hand V5 ROS 2](https://github.com/Wonikrobotics-git/allegro_hand_ros2_v5) | Manufacturer ROS 2 controller and visualization interfaces for Allegro Hand V5. | V5-specific source, firmware guidance and ROS 2 Humble setup; the source explicitly excludes V4 compatibility. [BSD-2-Clause source](https://github.com/Wonikrobotics-git/allegro_hand_ros2_v5/blob/80bd4a88d2c59b8ad0242ec3730302bde61c84fb/LICENSE). |
| [Allegro Hand V6 F ROS 2](https://github.com/Wonikrobotics-git/allegro_hand_ros2_v6_f) | Manufacturer ROS 2 Jazzy stack for the five-finger Allegro V6 F with pose tools and feedback recording. | Source and hardware/control/UI packages for V6 F; retained component notices and the exact 20-joint mapping matter. [MIT root notice; retained components apply](https://github.com/Wonikrobotics-git/allegro_hand_ros2_v6_f/blob/c61211150261df2486ef37749fc0efd7106093f1/LICENSE). |
| [DexHand CANFD interface](https://github.com/dexrobot/pyzlg_dexhand) | Python joint-control and ROS integration for DexHand hardware through ZLG CANFD adapters. | Interface code, feedback/logging utilities and hardware tests; native adapter drivers and hardware configuration are separate. [Apache-2.0 source](https://github.com/dexrobot/pyzlg_dexhand/blob/1ffd87c395f84c3e0178dc585be27ad04a2c47fe/LICENSE). |
| [LEAP Hand V2 Advanced API](https://github.com/leap-hand/LEAP_Hand_V2_Adv_API) | Version-specific control and inverse-kinematics interface for the hybrid rigid/soft LEAP V2 Advanced hand. | ROS 2 Humble-oriented setup, calibration records and pose-command interface; it is not the standard V2 SDK. [Source terms](https://github.com/leap-hand/LEAP_Hand_V2_Adv_API); a root license file was not confirmed. |
| [LEAP Hand V2 API](https://github.com/leap-hand/LEAP_Hand_V2_API) | Python and ROS 2 interfaces for the standard LEAP Hand V2. | SDK and calibration workflow for V2 hardware; a root license was not confirmed and v1/Advanced interfaces are separate. [Source terms](https://github.com/leap-hand/LEAP_Hand_V2_API); a root license file was not confirmed. |
| [SCHUNK SVH ROS 2 driver](https://github.com/SCHUNK-SE-Co-KG/schunk_svh_ros_driver) | ROS 2 device-control wrapper for the SCHUNK SVH five-finger hand. | Driver and separate standalone-library dependency; source license is GPL-3.0 and hardware setup is external. [GPL-3.0 driver source](https://github.com/SCHUNK-SE-Co-KG/schunk_svh_ros_driver/blob/5012aa3f10b3400a2dbfa2450aa7a44d5f78344d/LICENSE). |
| [Seed Robotics ROS Robothands](https://github.com/seedrobotics/ros_robothands) | ROS packages for Seed Robotics hand motor access and pressure-sensor integration. | Hand communication and FTS sensor packages; hardware, ROS version and vendor configuration must be matched. [GPL-3.0 source](https://github.com/seedrobotics/ros_robothands/blob/8a7f8de4d725df1228c1c0c93ad28ed2e646f78b/LICENSE). |
| [Shadow Robot interfaces](https://github.com/shadow-robot/sr_interface) | ROS interface packages and high-level command tools for Shadow Robot systems. | Selected interface repository is BSD-3-Clause; other Shadow packages, hand models and hardware have their own terms. [BSD-3-Clause interface code](https://github.com/shadow-robot/sr_interface/blob/01aca16f5a8d0ff468ff76eabf7c30af2df6c539/LICENSE). |

## Retargeting and motion collection

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Allegro hand teleoperation](https://github.com/Wonikrobotics-git/allegro_hand_teleoperation) | Manufacturer hand-retargeting application using vision or glove input with an external Allegro controller. | Hand-only teleoperation code; robot-arm control is separate. Licensing is split by code path and glove SDK access is external. [Path-specific MIT and CC BY-NC notices](https://github.com/Wonikrobotics-git/allegro_hand_teleoperation/blob/d2207c4b1153e63b29681dc425e1a66b14d15276/LICENSE). |
| [Dex Retargeting](https://github.com/dexsuite/dex-retargeting) | Optimization-based mapping from human hand motion to robot hand configurations. | Installable retargeting library and examples; rendering, tracking and robot command interfaces require their own dependencies. [MIT code](https://github.com/dexsuite/dex-retargeting/blob/3f56141bc8bd2760d5e452e382937269554ebb21/LICENSE). |
| [DexCap](https://github.com/j96w/DexCap) | Hand-motion capture, retargeting and imitation-learning workflow for dexterous manipulation. | Collection/processing/training code and dataset links; motion-capture hardware, vendor software and data terms are separate. [MIT code](https://github.com/j96w/DexCap/blob/4b0bed0966c87368f3cde4476aadb7585c3b94b5/LICENSE). |

## Simulation models and learning implementations

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Dex URDF](https://github.com/dexsuite/dex-urdf) | Robot-hand model collection with URDF descriptions and simulator-oriented visual/collision assets. | Model files for multiple hands; inspect original mesh/design notices and distinguish simulator assets from manufacturing plans. [MIT repository notice; asset provenance applies](https://github.com/dexsuite/dex-urdf/blob/f5e7132f22108164577fea4c25ef99b5cc0e1900/LICENSE). |
| [GET-Zero](https://github.com/real-stanford/get_zero) | Embodiment-aware dexterous control with procedural LEAP hand variants and deployment examples. | Training/deployment code and checkpoint/data links; no root license was confirmed, so reuse terms need clarification. [Upstream terms](https://github.com/real-stanford/get_zero); root license not confirmed. |
| [LEAP Hand Isaac Lab](https://github.com/leap-hand/LEAP_Hand_Isaac_Lab) | One-axis in-hand cube reorientation environment with LEAP deployment scripts. | README declares MIT and documents a particular Isaac Lab/Sim combination; dependencies, hand revision and exact task setup matter. [Upstream terms](https://github.com/leap-hand/LEAP_Hand_Isaac_Lab); root license not confirmed. |
| [MuJoCo Menagerie hand models](https://github.com/google-deepmind/mujoco_menagerie) | Curated simulator models including robot hands and grippers for MuJoCo. | Select a specific hand directory; model meshes and files have per-model licenses. These are simulator assets, not manufacturing plans. [Per-model licenses](https://github.com/google-deepmind/mujoco_menagerie/blob/c78175e250ba36b0c131b8886bdce64eb77bb22a/LICENSE). |
| [Visual Dexterity / dexenv](https://github.com/Improbable-AI/dexenv) | Visual in-hand object-reorientation learning implementation using a D’Claw hand. | Research code and experiment setup; new hand embodiments require their own dynamics and controller bindings. [MIT source](https://github.com/Improbable-AI/dexenv/blob/ad9634e9d26cf5555d18728244a58f5b412c1eb2/LICENSE). |

## Hardware and data with restricted or conflicting terms

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [DexGraspNet](https://github.com/PKU-EPIC/DexGraspNet) | Simulation-based dexterous grasp dataset with generation, validation and visualization tooling. | README assigns [CC BY-NC 4.0](https://github.com/PKU-EPIC/DexGraspNet#license) to the work and dataset; noncommercial restriction applies. [Upstream terms](https://github.com/PKU-EPIC/DexGraspNet); root license not confirmed. |
| [DexGraspNet 2.0](https://github.com/PKU-EPIC/DexGraspNet2) | Dexterous grasp generation in synthetic cluttered scenes with training and evaluation code. | Dataset/checkpoint links and legacy CUDA/Isaac Gym requirements; no root license was confirmed, so verify code, data and checkpoint terms separately. [Upstream terms](https://github.com/PKU-EPIC/DexGraspNet2); root license not confirmed. |
| [DexMimicGen](https://github.com/NVlabs/dexmimicgen) | Simulation environments and demonstration generation for bimanual dexterous manipulation. | Code and dataset links; NVIDIA research/evaluation-only license includes noncommercial use restrictions. Robot models and datasets have separate terms. [NVIDIA noncommercial research license](https://github.com/NVlabs/dexmimicgen/blob/940e8a1b3ad70eb1925ada6b364b197de6bb2af9/LICENSE). |
| [Dexplore](https://github.com/NVlabs/dexplore) | Dexterous policy learning combining motion retargeting and tracking from reference demonstrations. | NVIDIA noncommercial research license; GRAB data requires separate registration and cannot be redistributed. Hand assets inherit source terms. [NVIDIA noncommercial research license](https://github.com/NVlabs/dexplore/blob/d0b9320aa0495bf3df78d0cd44c2fad718f8a622/LICENSE). |
| [LEAP Hand API](https://github.com/leap-hand/LEAP_Hand_API) | Python, C++ and ROS interfaces for controlling LEAP Hand v1. | Root LICENSE states CC BY-NC 4.0 while the README labels code MIT; clarify the inconsistent notices before reuse. Hardware/design terms are separate. [Root CC BY-NC 4.0](https://github.com/leap-hand/LEAP_Hand_API/blob/b0d00c881d0119077b2cab771a6de44f5aaec904/LICENSE). |
| [Yale OpenHand hardware](https://github.com/grablab/openhand-hardware) | CAD and print files for modular underactuated robotic hand designs. | Design files and assembly links; noncommercial hardware terms apply and control software is provided separately. [CC BY-NC 3.0 designs](https://github.com/grablab/openhand-hardware/blob/b10197dcd79e7bcfa92c6d5a0bfa479e6a789fba/LICENSE.md). |

## Historical gripper interfaces

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Robotiq ROS legacy packages](https://github.com/ros-industrial/robotiq) | Historical ROS packages for Robotiq grippers and related hardware interfaces. | Source and device interfaces; the README marks the repository unmaintained and directs support elsewhere. [BSD root notice; package notices apply](https://github.com/ros-industrial/robotiq/blob/45196f6558fe8ba9d89bc8a105396c68c3e7e892/LICENSE). |
| [ROBOTIS RH-P12-RN](https://github.com/ROBOTIS-GIT/RH-P12-RN) | Publisher ROS packages and documentation links for the RH-P12-RN adaptive gripper. | ROS 1-era package branches and manufacturer e-manual links; current runtime compatibility is not established by this source review. [Apache-2.0 source](https://github.com/ROBOTIS-GIT/RH-P12-RN/blob/58d06e797fd3835527ff2488775003ebc65fa6d6/LICENSE). |

## Choosing a resource

1. Choose the required grasping capability and artifact type: design, purchased device API, simulation model, retargeter or learned policy.
2. Record hand revision, joint ordering, tendon/transmission conventions, limits, actuator interfaces and calibration. Human hand poses need retargeting before robot execution.
3. Evaluate contact and manipulation outcomes on the exact hand and task. Preserve asset/data licenses, failure recordings and any hardware-specific setup.

## Related directories

[RoboModels](https://github.com/RoboGoGoGo/RoboModels) is the broad model index.
[RoboVLA](https://github.com/RoboGoGoGo/RoboVLA), [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA), [RoboHands](https://github.com/RoboGoGoGo/RoboHands), [RoboSim2Real](https://github.com/RoboGoGoGo/RoboSim2Real), [RoboSensors](https://github.com/RoboGoGoGo/RoboSensors) and [RoboDeploy](https://github.com/RoboGoGoGo/RoboDeploy) provide focused catalogs.
See [RoboData](https://github.com/RoboGoGoGo/RoboData) for datasets, [RoboBench](https://github.com/RoboGoGoGo/RoboBench) for evaluation suites, [RoboSim](https://github.com/RoboGoGoGo/RoboSim) for simulators, [RoboHardware](https://github.com/RoboGoGoGo/RoboHardware) for complete robot platforms, [RoboTeleop](https://github.com/RoboGoGoGo/RoboTeleop) for collection systems and [RoboTools](https://github.com/RoboGoGoGo/RoboTools) for general software.

## Review and licensing

Review dates record inspection of official project documentation and available license notices. Inclusion does not establish that we have installed, reproduced, benchmarked or integrated a project. Publisher-reported results retain their original evaluation conditions. No ranking or universal robot compatibility is implied.

Code, pretrained weights, datasets, hardware designs and dependencies may have different terms. A linked code license does not license every artifact. Publicly readable files with no stated license are not treated as permission to reuse them; contributions should label unresolved terms explicitly.

Original directory text is licensed under [CC BY 4.0](LICENSE). Original validation code is licensed under [Apache 2.0](LICENSE-APACHE). Listed resources retain their own licenses. See [LICENSING.md](LICENSING.md). Attribute RoboGoGoGo and contributors, link the source and license, and identify modifications when reusing directory text.

To contribute, follow [CONTRIBUTING.md](CONTRIBUTING.md). Validate locally with `python3 scripts/check.py` and `git diff --check`.
