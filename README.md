# robot-linkerbot-linkerhando6

*[中文版](./README_CN.md)*

Robonix deployment for a **standalone LinkerHand O6** five-finger dexterous hand
(six axes, CAN bus) — no arm, no mobile base, no camera. The hand dances and
poses named gestures on voice or text command through pilot.

This repository is the **assembly**: the deployment manifest, the body model
(`soma.yaml` + URDF), and local configuration. The primitive and the skill each
live in their own repository and are fetched by `url:` at build time into
`rbnx-boot/cache/`.

## What it can do

| Capability | Tool | Example request |
|---|---|---|
| Finger dance, four routines | `gesture_dance` | "跳个舞" / "wiggle your fingers for 5 seconds" |
| Named static gestures | `make_gesture` | "握拳" / "比个 OK" / "show me three fingers" |
| Enumerate the gesture library | `list_gestures` | "what gestures can you make?" |
| Per-axis position / speed / torque | the hand primitive's contracts | (programmatic) |

Nine gestures — `open_palm`, `fist`, `ok`, `thumbs_up`, and the counting poses
`one`..`five` — with English and Chinese aliases. Four dance routines: `wave`,
`ripple`, `open_close`, `random`.

It cannot reach, lift, move or see anything: there is no arm and no camera in
this deployment. `soma.yaml`'s `cannot_do` states this explicitly so pilot does
not attempt object manipulation.

## Packages

| Section | Name | Repository |
|---|---|---|
| `primitive` | `o6_hand` | [primitive-linkerbot-o6-rbnx](https://github.com/syswonder/primitive-linkerbot-o6-rbnx) |
| `skill` | `hand_dance` | [skill-hand-dance-rbnx](https://github.com/syswonder/skill-hand-dance-rbnx) |

The primitive owns the CAN bus and serves the six `robonix/primitive/hand/*`
contracts. The skill is a pure consumer: it discovers the primitive through
atlas and drives it over gRPC. The LinkerHand SDK — which is not on PyPI — is
vendored inside the primitive package, so a build needs no extra network access
beyond fetching the two packages.

## Prerequisites

- **Hardware**: a LinkerHand O6 hand and a USB-CAN adapter, wired and powered.
- **`robonix-cli`** (`rbnx`) on `PATH`, with the robonix source tree registered
  (`rbnx setup` in that tree).
- **Python env** with `python-can`, `numpy`, `grpcio`, `grpcio-tools`, `mcp`,
  `fastmcp`. Both packages default to
  `$HOME/miniconda3/envs/bb_d1_robonix/bin/python3`; override per package with
  `LINKERHAND_O6_PYTHON` / `HAND_DANCE_PYTHON`.
- **An LLM endpoint** for pilot. Copy `.env.example` → `.env` and fill
  `VLM_BASE_URL` / `VLM_API_KEY` / `VLM_MODEL`. No image input is needed — this
  deployment has no camera, so the model is only a text planner.

## CAN setup

Bring the bus up **before** booting, at 1 Mbps:

```bash
sudo ip link set can0 up type can bitrate 1000000
ip -br link show can0          # confirm it exists and is up
```

The primitive will raise the interface itself if it is down, but that needs
elevated rights (`PREFLIGHT_SUDO_PASS`, see `.env.example`). Bringing it up
beforehand is preferred: then nothing in the deployment needs privileges.

Shut down any other controller on the bus first — the LinkerHand ROS/ROS2 SDK, a
mocap glove, the vendor GUI. Two writers on one CAN bus fight over the hand.

## Configuration

Everything tunable is in `robonix_manifest.yaml`:

- `hand_type` — `right` (CAN id `0x27`) or `left` (`0x28`). A wrong value means
  the hand never answers and init fails on the state readback.
- `can_iface` / `baudrate` — default `can0` at 1 Mbps.

The skill takes no config (`config: {}`) — routine, duration, gesture and hold
time are all per-call arguments.

## Build and run

```bash
rbnx build -f robonix_manifest.yaml     # fetch both packages + run their codegen
rbnx boot  -f robonix_manifest.yaml     # bring up the stack, until Ctrl-C
```

Then, in another shell:

```bash
rbnx caps -v                # every capability and its provider state
rbnx tools                  # the MCP tools pilot can call
rbnx chat                   # talk to the robot
```

`rbnx shutdown` tears down a stack brought up by `rbnx boot`.

After changing code in one of the package repos, drop the cached checkout or the
old copy keeps booting:

```bash
rbnx clean -f robonix_manifest.yaml --cache
rbnx build -f robonix_manifest.yaml
```

## Body model

`soma.yaml` describes a single body part — the hand — rooted at
`hand_base_link`, with the six actuated axes and the contracts serving them. It
is served verbatim to pilot as LLM body context.

`urdf/linkerhand_o6_right.urdf` is a standalone right-hand model derived from the
BeingBeyond D1 whole-body URDF, which mounts this same Linker six-axis hand: the
arm, head and base links were dropped and `hand_base_link` promoted to the root.
Joint names match the axis names the primitive reports through `hand/info`. The
distal joints are `mimic` — six actuators, with each distal link following its
proximal one mechanically. The vendor ships no O6 URDF in either its Python or
ROS2 SDK, which is why this is derived rather than imported.

The footprint in `soma.yaml` is the hand base's own static hull, not a drivable
base; soma validates that a footprint encloses the origin, and this deployment
has no chassis.

## Repository layout

```
robonix_manifest.yaml     # what to deploy, and with what config
soma.yaml                 # body model served to pilot
urdf/
  linkerhand_o6_right.urdf
  meshes/right_hand/*.STL
.env.example              # LLM endpoint + optional sudo password for CAN
```

`rbnx-boot/` (fetched packages and runtime logs) is git-ignored.

## Units

Every hand value is normalized to **[0, 1]** per axis: position `0` = open and
`1` = closed; speed and torque limits `0` = min and `1` = max. The O6 firmware's
raw 0–255 units — and the inverted polarity of its position values — are
converted inside the primitive package.

## Safety

- Secure the hand before the first run; a dance moves all five fingers at once.
- Lower the ceiling with `set_joint_torque_limits` before the first open/close to
  avoid pinching a finger or damaging a knuckle.
- The hand is commanded fully open at the end of every dance, on any error, and
  on shutdown — it is never left mid-clench. A `make_gesture` call without a hold
  time deliberately stays posed; call it again with `open_palm` to release.
- Keep hands and objects clear of the fingers while the stack is running.

## License

MulanPSL-2.0
