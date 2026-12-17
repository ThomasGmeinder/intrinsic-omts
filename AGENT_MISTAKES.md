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
