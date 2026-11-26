# Headless recording of a simulated cycle (`tools/viz/`)

`record_cycle.sh` records one OMTS cycle of a deployed simulation into an MP4
on a machine without a display: RViz renders the solution's world state on a
virtual X display while the cycle runs, and ffmpeg grabs it.

```bash
tools/viz/record_cycle.sh /tmp/omts_cycle.mp4
```

`docs/omts_cycle_amd_workstation.mp4` is such a recording (blind grid pick,
one cycle, 134 s, Ryzen AI Max+ PRO 395 workstation).

## Why the marker relay

The Flowstate ROS bridge publishes `/workcell_markers` for ROS 2 Lyrical:
meshes use the `service://` resource scheme and their poses assume an RViz
that turns glTF's Y-up meshes to Z-up on load. `marker_relay.py` makes them
usable on ROS 2 Jazzy (Ubuntu 24.04): it fetches each mesh once through the
`GetResource` service, republishes the markers on `/workcell_markers_local`
with `file://` meshes, locks them to their TF frames, and applies the Y-up
rotation. It needs `resource_retriever_interfaces` built for Jazzy (plain
CMake build of that package from `ros2/resource_retriever_service`).

## Known limitation

**The hand is not rendered correctly.** Robot motion, the cell, the CNC
enclosure and the workpiece are right, but the gripper and the wrist camera
are drawn detached from the flange (visible in the first frames of the
recording). The uniform Y-up correction evidently does not fit those meshes;
their marker poses need a per-mesh look.

If the scene stays empty, restart the bridge pod
(`kubectl delete pod -n app-resources rs-flowstate-ros-bridge-0`); it only
publishes the workcell on change.
