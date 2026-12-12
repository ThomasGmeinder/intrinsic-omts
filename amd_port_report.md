# Open Machine Tending Solution on AMD GPUs: summary of the port

The GPU work of the Open Machine Tending Solution (OMTS), pose estimation and
the camera rendering of the simulator, is done by services of Intrinsic Core.
Their port to AMD GPUs is in the branch `AMD_acceleration` of Intrinsic Core
and is described in `amd_port_report.md` at the root of that repository.

This branch holds what was added here to run, measure and show the demo on an
AMD workstation: 17 files, 12 of them new. The default configuration
`configs/omts/app_config.yaml` is unchanged.

## What was changed

| Part | Files | What the branch adds |
|---|---|---|
| Pick without the camera | `src/main.py`, `src/behaviors/pick.py`, `src/hardware/vision.py`, `src/utils/dynamic_frame_calculator.py`, `configs/omts/app_config_grid.yaml` | The setting `infeed_mode: grid`, which was refused before. The grasp frames are computed from the workpiece's pose in the world model instead of a pose estimate, by the same frame calculation. `app_config_grid.yaml` is the default cell in this mode. |
| Measurement | `tools/benchmark/capture_run.sh` | Resets the scene, runs a number of cycles and records once a second the GPU load, power and memory (read with AMD's `amd-smi`), the host's CPU and memory, and the usage of each pod. Writes a summary table. |
| Recording | `tools/viz/` | `record_cycle.sh` records a cycle of a deployed simulation into an MP4 on a machine without a display. A relay makes the workcell meshes displayable in RViz, the ROS visualizer, on ROS 2 Jazzy. |
| Recordings | `docs/omts_cycle_amd_workstation*.mp4`, `docs/omts_vision_cycle_amd_igpu*.mp4` | One cycle in grid mode and one vision-guided cycle with the pose estimation on the AMD GPU, each in real time and as a 5x time-lapse. |
| Housekeeping | `.gitignore` | Ignores `__pycache__/`. |

## Run, measure and record

Bring up the cluster from the Intrinsic Core checkout, with
`intrinsic_runtime/amd/recover_and_install.sh`. It deploys this solution in
simulation, built for the AMD GPU.

Run a vision-guided cycle, or a cycle in grid mode with
`configs/omts/app_config_grid.yaml`:

```
bazel run //src:omts_app -c opt \
  --override_module=intrinsic-core=<intrinsic-core checkout> -- \
  --address=localhost:17080 --config=configs/omts/app_config.yaml
```

Run one cycle and measure it:

```
tools/benchmark/capture_run.sh 1 configs/omts/app_config.yaml
```

Record one cycle (setup in [`tools/viz/README.md`](tools/viz/README.md)):

```
tools/viz/record_cycle.sh omts_cycle.mp4
```

## Known limits

- `MODULE.bazel` pins the upstream Intrinsic Core release 20261022.0. A build
  for the AMD GPU therefore needs `--override_module=intrinsic-core=` with a
  checkout of Intrinsic Core's branch `AMD_acceleration`.
- Grid mode picks one workpiece at the pre-grasp frame of the scene and trusts
  the world model. `capture_run.sh` resets the scene before each run for this
  reason.
- `capture_run.sh` and `record_cycle.sh` take their directories from the
  variables `RUNS_DIR`, `CORE_OVERRIDE` and `RRI_PREFIX`. The defaults fit the
  development machine.
- `capture_run.sh` reads the GPU figures with `amd-smi` and leaves them out
  on a machine without it.
