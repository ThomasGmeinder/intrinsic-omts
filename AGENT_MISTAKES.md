# Agent Mistakes

## 2026-12-16 — Documented a command with a flag that `inctl` rejects

- **Agent/tool:** Cursor agent (Auto)
- **Task:** Add the cluster bring-up steps to `README.md` section 4.0.
- **Mistake:** The first draft told the reader to run
  `inctl solution list --address=localhost:17080` and claimed the user must be
  in the group `docker`; neither was verified.
- **Evidence:** Earlier in the same turn that command printed
  `Error: unknown flag: --address`; the scripts read (`recover_and_install.sh`)
  use `sg containerd`, not `docker`.
- **Cause:** The command was written from the pattern of other `inctl`
  commands without running it or reading its help, and the group list was
  taken from `id` output instead of from the scripts.
- **Correction:** The README now uses `curl .../healthz` and
  `inctl asset list --address=...`, and names only the group `containerd`.
- **Prevention:** Before a command goes into documentation, run it (or its
  `--help`) and check each prerequisite against the script that needs it.
- **Rule or skill updated:** `AGENTS.md`, section 6, checklist item 6.
- **Status:** corrected

## 2026-12-17 — Kept an old pipeline pin when merging upstream, breaking the pose estimator

- **Agent/tool:** Cursor agent
- **Task:** Merge `upstream/main` into the `AMD_acceleration` branch of
  `intrinsic-core`, preferring the AMD changes.
- **Mistake:** The `--ours` resolution of `bazel/non_module_deps.bzl` kept the
  old `foundationpose_perception_pipeline` commit (4d79cf0) while upstream's
  `nvidia_pose_estimator_service.py` already needed the newer one. Bazel
  analysis and the OMTS tests passed, so the merge was reported as done.
- **Evidence:** `run_pose_estimation` failed with `PoseEstimator.__init__() got
  an unexpected keyword argument 'retain_pose_context'`; the call is at
  `nvidia_pose_estimator_service.py:653`.
- **Cause:** A pin and its patch were resolved in favor of ours without
  checking that the service code of the merged tree matches that pin, and only
  analysis and unit tests were run.
- **Correction:** The pin is upstream's commit cd4965a again and the AMD patch
  was ported to it (core commit `cec4b43d`); registration and
  `run_pose_estimation` now succeed.
- **Prevention:** After resolving a pinned dependency or a patch in favor of
  ours, run the end-to-end check that uses it (deploy, register, run), not only
  the analysis and the unit tests.
- **Rule or skill updated:** `AGENTS.md`, section 6, checklist item 6.
- **Status:** corrected
