# CLAUDE.md

AgriSORT (ICRA 2024, arXiv 2309.13393): tracking-by-detection of table grapes. A YOLOv5s detector finds
the bunches, sparse optical flow gives the camera motion, a 4-state Kalman filter (centre, width, height)
is moved by that motion, and IoU + Hungarian assignment links detections to tracks. Pure Python.

## Layout
- `agriSORT.py`: entry point; loads `./yolov5` (a separate clone) through `torch.hub`, writes `runs/trackN/agriSORT.txt` (MOT format)
- `tracker/tracker.py`: camera motion (`camera_motion_computation`), association, track life cycle
- `tracker/kalmanFilter.py`: prediction with the affine matrix or homography, update
- `tools/data_manager.py`: image folder or video loader, output folder; `tools/visualizer.py`: OpenCV window
- `tools/bags_to_*.py`: rosbag to images (need ROS 1, not used); `tools/cvat_to_mot.py`: only an import

## Run
- Needs `./yolov5`, the authors' `best.pt` and the dataset (links in the README).
- `python3 agriSORT.py -v "" -s Dataset/CloseUp1/Images/`. `-v` has `type=bool`, so only the empty string
  switches the window off (with it, each frame waits for a key). The default source, `Dataset/CloseUp1/`,
  is the parent of the image folder in the published dataset.
- `--features optical_flow|orb` (lower case), `--transform affine|homography`.
- There is no evaluation script and no training code.

## Docker (replication files)
- `Dockerfile`: Python 3.10, torch 1.13.1+cu116, YOLOv5 at the commit recorded in this repository's history,
  plus TrackEval and SORT (third-party, evaluation only). Usage in its header.
- `docker/fetch_data.py <data>`: public weights and dataset (1.6 GB)
- `docker/run_demo.py`: unmodified `agriSORT.py` on the four sequences, comparison with Table II; `--sort` adds SORT, `--all` SORT and Table III.
  The exit code only covers the working parts; `-e STRICT=1` also asks for the paper's scores (not reached).
- `-e PATCHES=all` (or numbers): applies the five corrections of `docker/patches/` to a copy at run time (`docker/patching.py`)
- `docker/evaluate.py`: TrackEval wrapper; `docker/sort_baseline.py`: official SORT with the same detections
- `docker/test_remarks.py`: small tests of the association errors; `docker/try_patches.py`: patches and thresholds with stored detections
