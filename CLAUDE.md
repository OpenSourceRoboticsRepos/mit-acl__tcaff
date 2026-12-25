# CLAUDE.md

## What this is

TCAFF (Peterson, Lusk, Avila, How, "TCAFF: Temporal Consistency for Robot Frame Alignment", ICRA 2025,
arXiv 2405.05210): two robots exchange sparse object maps; CLIPPER proposes several alignments of the
maps each second, and a multiple-hypothesis Kalman filter keeps the sequence that is consistent over time.
No initial frame is needed. Pure Python on top of `clipperpy` (mit-acl/clipper). Formerly named MOTLEE.

## Layout

- `tcaff/tcaff/`: `tcaff.py` (exploring trees, main tree), `tree.py`, `node.py` (Kalman update, cost),
  `tcaff_manager.py` (maps -> CLIPPER -> filter; noise matrices are constants here).
- `tcaff/realign/`: `frame_aligner.py` (CLIPPER, several near-optimal solutions, ICP with Open3D),
  `wls.py` (weighted Arun), `object_map.py`.
- `tcaff/mot/`: distributed tracker, used for the object maps (static model) and for pedestrians.
- `tcaff/fastsam3D/`: RGB-D image -> 3D segment centroids, widths, heights.
- `demo/demo.py` + `demo/params/tcaff_mot_dataset.yaml`: four robots, 12 pairs. Needs the authors' data set
  (Google Form): `$TCAFF_MOT_DATASET/data/kimera_odom/<robot>.bag`, `fastsam_data/<robot>.json`.
  The demo aligns frames only; it does not run the pedestrian tracker or compute MOTA.

## Build / run (upstream)

`pip install .` (three dependencies use `git+ssh://`, so an SSH key registered at GitHub is needed), CLIPPER
from source, then `python3 demo/demo.py --params demo/params/tcaff_mot_dataset.yaml --output results/x.png`.

## Docker (replication)

- `Dockerfile` (ubuntu:22.04, CPU only): pinned Python packages, CLIPPER e514dc2, the package itself.
- `docker/run_demo.sh` (default): simulated data. `make_dataset.py` writes bags and JSON for the unmodified
  `demo.py` (C1); `compare_sim.py` compares TCAFF with single CLIPPER solutions (C2), lets a robot leave
  and return (C3), and runs the released tracker on pedestrians (C5). `simulate.py`: world and sensors;
  `common.py`: builds the authors' classes as `demo.py` does.
- `docker/run_kimera.sh`: real data (C4), open Kimera-Multi subset from `fetch_kimera_subset.sh`;
  `kimera_detect.py` runs FastSAM3D on the CPU, `kimera_align.py` runs mapping and TCAFF.

```bash
docker build --progress=plain -t osrr/mit-acl__tcaff:demo .
mkdir -p out && chmod 777 out
docker run --rm --cpus=2 -v "$PWD/out:/out" osrr/mit-acl__tcaff:demo          # short (about 7 min); -e FULL=1: all simulated tests, about 1 h
bash docker/fetch_kimera_subset.sh <data>                                      # 4.5 GB
docker run --rm --cpus=2 -v <data>:/data:ro -v "$PWD/out:/out" osrr/mit-acl__tcaff:demo docker/run_kimera.sh
```

Every criterion is printed with its limit; the exit code only covers the working parts (`-e STRICT=1` for all). A plain `pip install .` also needs `numpy<2` and `scipy<1.15` for `demo.py`.
