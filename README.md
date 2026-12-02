<div align="center">

<a href="https://anonymous-for-sub.github.io/MimicX/">
  <img src="docs/assets/branding/mimicx-full-logo.svg" alt="MimicX" width="680">
</a>

<h1>MimicX: Policy-in-the-Loop Supervision Refinement<br>for Video-Driven Humanoid Motion Tracking</h1>

<p>
  <a href="https://anonymous-for-sub.github.io/MimicX/"><img src="https://img.shields.io/badge/Project-Website-D45B4C?style=flat-square" alt="Project website" height="23"></a>
  <a href="docs/ARTIFACTS.md"><img src="https://img.shields.io/badge/Review-Policies-D45B4C?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="Hugging Face policies" height="23"></a>
  <a href="docs/ARTIFACTS.md"><img src="https://img.shields.io/badge/Review-Assets-3B78A8?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="Hugging Face assets" height="23"></a>
</p>
<p>
  <a href="https://github.com/Anonymous-for-Sub/MimicX/actions/workflows/tests.yml"><img src="https://github.com/Anonymous-for-Sub/MimicX/actions/workflows/tests.yml/badge.svg?branch=main" alt="CPU tests" height="20"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.10%2B-3B78A8?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python 3.10 or newer" height="20"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-23866B?style=flat-square" alt="Code license: Apache-2.0" height="20"></a>
</p>

**[Overview](#overview) &middot; [Quickstart](#quickstart) &middot; [Policies & Assets](#policies-and-assets) &middot; [Documentation](#documentation)**

<a href="https://anonymous-for-sub.github.io/MimicX/#policies">
  <img src="docs/assets/media/readme-tennis-motion.png" alt="Successive poses of the recorded MimicX G1 tennis policy, arranged across a tennis-court presentation scene" width="1000">
</a>
<p><sub>Recorded G1 tennis policy motion. Successive poses are arranged spatially for visualization.</sub></p>

</div>

## Overview

**MimicX** learns humanoid tracking policies from video-derived motion and
uses policy execution feedback to refine their training supervision. Rollout
diagnosis identifies difficult time windows and body regions; bounded
objective and curriculum candidates guide policy continuation. Repeated
execution checks determine whether to accept a candidate or retain the
current policy.

<p align="center">
  <strong>Skill construction:</strong> Human video &middot; Human reconstruction &middot; Robot reference &middot; Tracking policy<br>
  <strong>Policy feedback:</strong> Policy rollout &middot; Failure diagnosis &middot; Supervision refinement &middot; Verified continuation
</p>

| Component | What it does |
| :--- | :--- |
| **Video-to-policy pipeline** | Connects GVHMR / SMPL-X reconstruction, GMR retargeting and PPO tracking in MuJoCo / MjLab. |
| **Task-aware AutoRefine** | Uses failure windows and body-error channels to propose targeted objectives and curricula. |
| **Repeated execution gate** | Checks execution improvements and tracking guards before replacing the current policy; records acceptance or protection. |
| **MimicX-HLoop** | Overlaps GPU rollout and CPU diagnosis while preserving policy-selection decisions. |

Within each automated loop, the registered reference stays fixed while
training objectives and curricula are refined. Input reference preparation
is a separate stage. The [method documentation](docs/METHOD.md) describes
the training and selection procedure; the [project website](https://anonymous-for-sub.github.io/MimicX/)
contains the visual comparisons and numerical results.

## Quickstart

**Reproduce the paper numbers without training.** From the repository root, run
`python3 scripts/paper_evidence.py`. It reads the released study tables, prints
completion for all four methods, and compares nominal world-space error at
matched completion. It also shows real accepted and protected policies, including
the two higher-reward candidates rejected for earlier failure.
[Data and decision rule](docs/METHOD.md#replaying-the-evidence).

### Install the core package

```bash
git clone https://github.com/Anonymous-for-Sub/MimicX.git
cd MimicX
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[dev,visualization]'
python -m pytest -q
```

The CPU test suite includes deterministic subprocess fixtures for the complete
refinement cycle. It requires neither body models nor pretrained policies.
Physics training and evaluation additionally use the
[pinned tracking backend](dependencies/README.md).

### Choose a workflow

| Goal | Start here |
| :--- | :--- |
| **Run a released policy** | [Verify a paired policy/reference](docs/DEMONSTRATIONS.md), then evaluate with the pinned runtime. |
| **Continue or record a policy** | Use [checkpoint continuation](docs/CONTINUATION.md) and [camera/contact-aware recording](docs/RECORDING_AND_CONTACT.md). |
| **Learn a skill from a new video** | Follow [video reconstruction, retargeting and tracking](docs/QUICKSTART.md). |
| **Refine an existing policy** | Create a manifest and [run or resume AutoRefine](docs/QUICKSTART.md#autorefine). |
| **Inspect refinement on CPU** | Run the [two-round walkthrough](docs/QUICKSTART.md#cpu-walkthrough) to see how repeated execution selects the next training checkpoint. |
| **Reproduce the 12-motion comparison** | Follow the [matched-budget protocol](docs/CONFIRMATION.md) for preparation, continuation and held-out evaluation. |
| **Check HLoop decisions on CPU** | [Compare scheduling modes on the same workload](docs/HLOOP.md#cpu-parity-check). |
| **Reproduce the paper protocols** | Prepare the inputs using the [reproduction guide](docs/REPRODUCIBILITY.md). |

GPU entry points use the compute allocation provided by your environment.
Device IDs are process-visible indices; launchers preserve inherited GPU
visibility. The core package does not install a CUDA runtime.

## Policies and Assets

Policy and reference preparation is documented in the anonymous artifact guide. **Start with one task:**

<p>
  <a href="docs/ARTIFACTS.md"><strong>Tennis</strong></a> &nbsp;&middot;&nbsp;
  <a href="docs/ARTIFACTS.md"><strong>Football</strong></a> &nbsp;&middot;&nbsp;
  <a href="docs/ARTIFACTS.md"><strong>Dance</strong></a> &nbsp;&middot;&nbsp;
  <a href="docs/ARTIFACTS.md"><strong>Kung Fu</strong></a>
</p>

| Release | Contents |
| :--- | :--- |
| [**MimicX-Policies**](docs/ARTIFACTS.md) | Recommended final policies, multi-seed baselines, warmstarts, candidate checkpoints and training settings. |
| [**MimicX-Assets**](docs/ARTIFACTS.md) | Matching robot references, public configurations, execution records and reproduction metadata. |

The [artifact usage guide](docs/ARTIFACTS.md)
covers selective downloads and reconstruction of the exact core input bundle.
Pair each policy with its recorded reference and configuration: G1 29-DoF
and historical 23-DoF policies use different model layouts.

The [versioned demonstration entry point](docs/DEMONSTRATIONS.md) supports nine
standalone PPO policies and a separately identified Parkour hybrid controller.
Later continuations remain separate from the frozen paper archive. This review
release uses local artifact paths and omits public hosting account identities.

## Documentation

| Guide | Scope |
| :--- | :--- |
| [Installation](dependencies/README.md) | External dependencies, pinned backend setup and model requirements |
| [Video to Policy](docs/QUICKSTART.md) | Reconstruction, retargeting, warmstart training and AutoRefine |
| [Released Demonstrations](docs/DEMONSTRATIONS.md) | Task-based downloads and policy evaluation |
| [Continuation](docs/CONTINUATION.md) | Checkpoint recovery and terrain-aware policy continuation |
| [Recording and Contact](docs/RECORDING_AND_CONTACT.md) | Source-camera recording, baseline playback and contact-causal replay |
| [Hybrid Control](docs/HYBRID_CONTROL.md) | Parkour actor-prefix and predictive-controller replay |
| [Method](docs/METHOD.md) | Diagnosis, proposals, continuation and acceptance rules |
| [Paper Reproduction](docs/REPRODUCIBILITY.md) | Registered inputs, controlled comparisons and evaluation protocols |
| [HLoop](docs/HLOOP.md) | Heterogeneous execution, scheduling modes and parity checks |
| [Visualization](docs/VISUALIZATION.md) | Rollout videos, screenshots and exact-state replay |
| [Release Notes](docs/RELEASE.md) | Available components and tested workflows |

<details>
<summary><strong>Repository structure</strong></summary>

| Directory | Purpose |
| :--- | :--- |
| `mimicx/refinement/` | Diagnosis-conditioned search, verification and persistent state |
| `mimicx/experiments/` | Matched motion-study execution and baseline evaluation |
| `mimicx/runtime/` | Dependency-aware execution and parity checks |
| `mimicx/adapters/` | Motion-format bridge |
| `mimicx/evaluation/` | Metric reduction and experiment evidence utilities |
| `mimicx/visualization/` | Replay, source-object registration, camera and geometry utilities |
| `dependencies/backend_overlay/` | Tracking backend modifications |
| `dependencies/assets/` | Attributed third-party visualization assets |
| `scripts/` | Setup, conversion, training-loop and export entry points |
| `mimicx/configs/paper/` | Paper experiment settings and input specifications |
| `docs/` | Project website and reproduction documentation |
| `tests/` | Portable CPU regression tests |

</details>

<details>
<summary><strong>Website and numerical data</strong></summary>

The [project website](https://anonymous-for-sub.github.io/MimicX/) presents the
method, paired policy videos and numerical evidence. Measured results live
only under `docs/assets/results/`, separate from implementation and runtime
inputs. The static page can also be opened from [docs/index.html](docs/index.html).
See [website maintenance](docs/WEBSITE.md) for rebuilding and publishing it.

</details>

## Acknowledgments and License

MimicX builds on **GVHMR, GMR, SMPL-X, MuJoCo, MjLab and RSL-RL**.
Upstream projects, pinned dependencies and their notices are listed in
[dependencies](dependencies/README.md).

Code is released under [**Apache-2.0**](LICENSE). Included Unitree hand
visualization assets retain BSD-3-Clause, and the tracking backend retains
its upstream notices. Body models, source videos, datasets and third-party
weights follow their providers' terms; obtain the required authorized inputs
separately. Demonstration imagery and scene assets retain their respective
rights. Policy checkpoints are hosted on Hugging Face, not stored in Git.
