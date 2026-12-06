# CLAUDE.md

## What this is

Fisher Information Field (FIF): a voxel map that stores, per voxel, rotation-independent
"information kernels" summed over all 3D landmarks, so that the Fisher information (or a metric
such as trace / determinant / min eigenvalue) of a 6-DoF camera pose can be queried in constant
time instead of iterating over the point cloud. ICRA 2019 paper "Beyond Point Clouds: Fisher
Information Field for Active Visual Localization" (quadratic visibility approximation, info and
trace kernels); the master branch also contains the later arXiv 2020 / TRO version (GP visibility
approximation, planners). The original ICRA19 code is on the upstream `icra19` branch; this
checkout is master (76d7b83), where the ICRA19 quadratic kernels are kept (`quadratic_factor_*`,
`quad_info_factors`, `quad_trace_factors`).

## Layout (ROS Melodic catkin packages)

- `act_map/` core library (ROS independent): `include/act_map`, `src`, vendored Voxblox voxel
  hashing (`src/voxblox`, `proto/`). Experiments in `exp/` (built as executables), python analysis
  in `scripts/`, gtests in `tests/`, synthetic maps in `maps/`, GP visibility profiles in
  `params/fov_approximator_gp`.
  - `exp_complexity`: build/query time and memory of info/trace kernels vs point cloud (ICRA19 Table I).
  - `exp_optim_orient` (+ `scripts/exp_optim_orient.py <map>`): optimal view directions on
    `two_walls` / `four_walls` (ICRA19 Fig. 3).
  - `exp_compare_diff_maps` (+ `scripts/exp_compare_diff_maps.py`): quadratic and GP fields vs point
    cloud (memory, query time, FIM error, optimal orientations; arXiv 2020 version).
- `act_map_ros/`: ROS wrappers / nodes; `act_map_msgs/`: messages.
- `act_map_exp/`: RRT* (OMPL) and quadrotor trajectory optimisation (mav_trajectory_generation,
  Ceres) using the FIF; needs pre-built warehouse maps (`exp_data/download.sh`, ~2 GB) and the
  photorealistic Unreal/Isaac warehouse for the localization-accuracy evaluation.
- `unrealcv_bridge/`: UnrealCV client (compiled because act_map depends on it; not used here).
- `third_party/`: rpg_common(_ros), rpg_vi_utils, mav_msgs, mav_trajectory_generation.
- `dependencies.yaml`: other catkin deps (catkin_simple, eigen/glog/gflags/protobuf_catkin,
  minkindr(_ros), eigen_checks, voxblox) imported with vcs.

## Build (native)

Ubuntu 18.04 + ROS Melodic, see README: `catkin config --extend /opt/ros/melodic --cmake-args
-DCMAKE_BUILD_TYPE=Release`, `vcs import < dependencies.yaml`, `touch
minkindr/minkindr_python/CATKIN_IGNORE`, `catkin build`. Experiments locate params and write
results relative to their source dir (`__FILE__`), into `act_map/trace/`.

## Docker (replication)

- `Dockerfile` (root): `ros:melodic-perception-bionic`, apt Ceres/OMPL/protobuf, deps from
  `docker/dependencies.https.yaml` (HTTPS, pinned commits), builds act_map, act_map_ros,
  act_map_exp and the act_map gtests with `-j3`.
- `docker build --progress=plain -t osrr/uzh-rpg__rpg_information_field:demo .`
- `docker run --rm --cpus=3 -v <out>:/out osrr/uzh-rpg__rpg_information_field:demo` runs
  `docker/run_demo.sh`: gtests (`docker/run_tests.sh`), exp_complexity with the Table I setting,
  exp_optim_orient on two_walls/four_walls with `docker/optim_orient_errors.py`, and
  exp_compare_diff_maps + analysis; ends with `[demo] RESULT: PASS|FAIL`.
- `docker/nolatex.py` runs the upstream plotting scripts headless without LaTeX (Agg backend,
  usetex dropped) without modifying them.
- CPU only; no Unreal/Isaac. ROS master, if needed, on port 11630 (ROS_MASTER_URI preset).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/uzh-rpg__rpg_information_field:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/uzh-rpg__rpg_information_field:demo osrr/uzh-rpg__rpg_information_field:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
