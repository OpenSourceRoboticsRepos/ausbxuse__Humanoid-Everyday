# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Tooling for the **Humanoid Everyday** dataset (ICRA 2026): ~260 everyday tasks teleoperated on Unitree
G1 and H1 humanoids (Apple Vision Pro), 40 episodes per task, 30 Hz, ~500 GB raw / ~1 TB LeRobot.
The repo contains no model or training code, only:

- `humanoid_everyday/core.py` -> `Dataloader(task_zip)`: extracts a per-task zip next to itself, indexes every
  `data.json` it finds (one per episode) and gives random access `ds[episode][step]` (slices/lists use a
  thread pool). Each frame is the `data.json` dict plus decoded `image` (JPG/PNG -> uint8 480x640x3),
  `depth` (raw uint16 480x640, **lzma-compressed** `.lzma` files) and `lidar` (PCD via open3d, Nx3 float32;
  file names are fixed up to 6 decimals before reading). `display_image/display_depth_point_cloud/
  display_lidar_point_cloud` open GUI windows (PIL `show`, `o3d.visualization.draw_geometries`); depth
  back-projection uses hard-coded intrinsics, not the per-robot ones listed in README.
- `humanoid_everyday/test.py`: the README example (hard-coded zip path).
- `scripts/he2lerobot.py`: raw `<root>/<category>/<task>/episode_N/` -> LeRobot v2.0 (parquet per episode with
  depth/lidar/imu/odometry/joints/tactile, mp4 egocentric video, `meta/*.json(l)`); `--push` uploads to HF.
  Must be run with cwd=`scripts/` (reads `task_description_dict.json` from cwd). Action order is
  **hand (left,right) + arm sol_q** there, whereas README builds **arm + hand**.
- `assets/utils/plot.py`: task-distribution figure.

Schema notes: G1 frames have a `robot_type` field, 15 leg / 14 Dex3 hand joints, 7-dim hand angles per side
and 9 tactile sensors per hand; H1 has 13 leg / 12 Inspire hand joints and 12-dim internal hand
representation that README converts to 6 angles per hand.

## Commands

```bash
pip install -e .                       # numpy, open3d, tqdm (+ Pillow, used but not declared)
python -c "from humanoid_everyday import Dataloader; ds=Dataloader('task.zip'); print(len(ds), ds[0][0].keys())"
cd scripts && python he2lerobot.py --data-root <root> --work-dir <out> --num-workers 4   # no --push
```

Data: per-task zip links (public Dropbox) are in the Google sheet linked from README; LeRobot versions on HF
(`USC-GVL/humanoid-everyday`, lite `-H1`/`-G1`, now redirecting to `USC-PSI-Lab/...`).

## Docker (replication)

- `Dockerfile` (python:3.10-slim, open3d 0.18 CPU, numpy<2, datasets/imageio for he2lerobot), entrypoint
  `docker/demo/run_demo.sh` -> `docker/demo/run_demo.py`: full Dataloader pass over a task, schema/dim/rate
  checks, sampled RGB/depth/LiDAR loading, README example, headless display_* (writes PLY/PNG), he2lerobot
  on 2 episodes; prints `[demo] RESULT: PASS|FAIL`.
- `docker/fetch_task.sh <dir> [task]` downloads a task zip from the sheet (`--list` shows which Dropbox links
  are currently enabled; many are "Temporarily Disabled").

```bash
docker build --progress=plain -t osrr/ausbxuse__humanoid-everyday:demo .
docker/fetch_task.sh /path/to/data compress_a_small_air_pump_g1
docker run --rm --name osrr_he_demo -v /path/to/data:/data osrr/ausbxuse__humanoid-everyday:demo
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/ausbxuse__humanoid-everyday:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/ausbxuse__humanoid-everyday:demo osrr/ausbxuse__humanoid-everyday:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
