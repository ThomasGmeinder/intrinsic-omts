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

## 2026-12-17 — Gave a sudo check that did not test the rule it was meant to confirm

- **Agent/tool:** Cursor agent
- **Task:** Unblock `recover_and_install.sh`, which needs passwordless root through `sudo systemd-run`.
- **Mistake:** I told the user that `sudo -n true && echo ok` printing `ok` confirms the passwordless rule. The rule covers only `/usr/bin/systemd-run`, so `sudo -n true` fails without the rule. The check only passed in the user's terminal because its sudo credential cache was warm from an earlier `sudo tee`.
- **Evidence:** In the agent's shell, `sudo -n true` printed `sudo: a password is required`. `sudo -n systemd-run --wait --pipe --collect --quiet -- /bin/true` printed `rule-ok`. `sudo -n -l` lists `(root) NOPASSWD: /usr/bin/systemd-run, /usr/bin/systemctl`.
- **Cause:** I wrote the check from the rule's intent instead of from the exact command the script runs (`ROOT_RUN` in `recover_and_install.sh:42`).
- **Correction:** The check now runs the script's own command, `sudo -n systemd-run --wait --pipe --collect --quiet -- /bin/true`, and the run was started after it passed.
- **Prevention:** A check that confirms a sudo rule runs the exact command the script runs, with `-n`, from the same shell that will run the script, and not a different command.
- **Rule or skill updated:** `AGENTS.md`, section 6, checklist item 6 (the line about running a command before it goes into documentation).
- **Status:** corrected

## 2026-12-17 — Reported the bring-up script as verified while its register step failed

- **Agent/tool:** Cursor agent
- **Task:** Run `intrinsic_runtime/amd/recover_and_install.sh` to unblock verification of the AMD flow.
- **Mistake:** The script's last step, `register_using_ioc_train_service`, ran with `--refinement_iters=5`, a flag the tool no longer has. The script piped the output through `tail -1` and still printed `DONE`. The README (§4.0) and the PR text describe this script as the one-command bring-up, and that was not verified before this run.
- **Evidence:** `/mnt/models/opt/recover.log` at 13:43:18 reads `Pass --helpshort or --helpfull to see help on flags.` followed by `DONE`. `--help` of the tool lists no `--refinement_iters`.
- **Cause:** The flag was copied into the script from an earlier tool version, and the script's error handling does not check the exit code of the register step.
- **Correction:** Core commit `d95d1f97` removes the flag and makes the register step stop the script on failure. The step was re-run by hand and succeeded.
- **Prevention:** Before a script is documented as a one-command run, run the whole script once and read its exit code, not only its last line.
- **Rule or skill updated:** `AGENTS.md`, section 6, checklist item 6 (the line about running a command before it goes into documentation).
- **Status:** corrected
