# Awesome Robot Hands and Dexterous Manipulation

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robohands/).

A curated guide to robot hands, grippers, hand models, retargeting, dexterous manipulation and supporting data-collection tools.

**8 curated projects and resources.** Initial source review: **2026-12-17**.

Entries distinguish manufacturing designs, device APIs, simulation models, learning code and grasp datasets. A simulation model is not a buildable hand, and a hand tracker is not a complete robot controller. Complete robot platforms belong in RoboHardware; general collection systems belong in RoboTeleop.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [Retargeting and motion collection](#retargeting-and-motion-collection)
- [Simulation models and learning implementations](#simulation-models-and-learning-implementations)
- [Hardware and data with restricted or conflicting terms](#hardware-and-data-with-restricted-or-conflicting-terms)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## Retargeting and motion collection

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Dex Retargeting](https://github.com/dexsuite/dex-retargeting) | Optimization-based mapping from human hand motion to robot hand configurations. | Installable retargeting library and examples; rendering, tracking and robot command interfaces require their own dependencies. [MIT code](https://github.com/dexsuite/dex-retargeting/blob/main/LICENSE). |
| [DexCap](https://github.com/j96w/DexCap) | Hand-motion capture, retargeting and imitation-learning workflow for dexterous manipulation. | Collection/processing/training code and dataset links; motion-capture hardware, vendor software and data terms are separate. [MIT code](https://github.com/j96w/DexCap/blob/main/LICENSE). |

## Simulation models and learning implementations

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [GET-Zero](https://github.com/real-stanford/get_zero) | Embodiment-aware dexterous control with procedural LEAP hand variants and deployment examples. | Training/deployment code and checkpoint/data links; no root license was confirmed, so reuse terms need clarification. [Upstream terms](https://github.com/real-stanford/get_zero); root license not confirmed. |
| [LEAP Hand Isaac Lab](https://github.com/leap-hand/LEAP_Hand_Isaac_Lab) | One-axis in-hand cube reorientation environment with LEAP deployment scripts. | README declares MIT and documents a particular Isaac Lab/Sim combination; dependencies, hand revision and exact task setup matter. [Upstream terms](https://github.com/leap-hand/LEAP_Hand_Isaac_Lab); root license not confirmed. |
| [MuJoCo Menagerie hand models](https://github.com/google-deepmind/mujoco_menagerie) | Curated simulator models including robot hands and grippers for MuJoCo. | Select a specific hand directory; model meshes and files have per-model licenses. These are simulator assets, not manufacturing plans. [Per-model licenses](https://github.com/google-deepmind/mujoco_menagerie/blob/main/LICENSE). |

## Hardware and data with restricted or conflicting terms

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [DexGraspNet](https://github.com/PKU-EPIC/DexGraspNet) | Simulation-based dexterous grasp dataset with generation, validation and visualization tooling. | README assigns [CC BY-NC 4.0](https://github.com/PKU-EPIC/DexGraspNet#license) to the work and dataset; noncommercial restriction applies. [Upstream terms](https://github.com/PKU-EPIC/DexGraspNet); root license not confirmed. |
| [LEAP Hand API](https://github.com/leap-hand/LEAP_Hand_API) | Python, C++ and ROS interfaces for controlling LEAP Hand v1. | Root LICENSE states CC BY-NC 4.0 while the README labels code MIT; clarify the inconsistent notices before reuse. Hardware/design terms are separate. [Root CC BY-NC 4.0](https://github.com/leap-hand/LEAP_Hand_API/blob/main/LICENSE). |
| [Yale OpenHand hardware](https://github.com/grablab/openhand-hardware) | CAD and print files for modular underactuated robotic hand designs. | Design files and assembly links; noncommercial hardware terms apply and control software is provided separately. [CC BY-NC 3.0 designs](https://github.com/grablab/openhand-hardware/blob/master/LICENSE.md). |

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
