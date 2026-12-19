<h2 align="center">DA-LIVGS: Degradation-Aware LiDAR–Inertial–Visual Gaussian Splatting SLAM with Adaptive Geometric Constraints and Spatiotemporal Appearance Modeling ✨</h2>

<p align="center">
  <img src="docs/assets/method_framework_overview.png" alt="DA-LIVGS framework" width="900" />
</p>

DA-LIVGS is a LiDAR–inertial–visual Gaussian Splatting SLAM system for challenging scenes with weak geometry, weak texture, exposure changes, low illumination, and tunnel-like motion. This pre-acceptance snapshot provides the project organization, configuration files, interfaces, documentation, and selected implementation components. The complete implementation will be added after paper acceptance. The figures, tables, configuration metadata, and benchmark references below document the paper results, while this snapshot does not claim end-to-end reproduction from the checked-out source.

## Release roadmap 🗺️

- [x] Project structure, interfaces, and selected implementation components
- [x] Paper-profile configuration and launch files
- [x] Build, run, and validation workflow documentation
- [ ] Additional evaluation utilities and supplementary material
- [ ] Complete source release after paper acceptance

The complete implementation and reproduction-ready source tree will be released after the paper is accepted. Until then, use this repository for the documented interfaces, configurations, benchmark metadata, and paper-result references only.

## Datasets 📦

Download the datasets from their original project pages and keep the downloaded files outside this repository.

- [R3LIVE dataset](https://github.com/ziv-lin/r3live_dataset)
- [FAST-LIVO](https://github.com/hku-mars/FAST-LIVO)
- [FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2) and the [HKU-MARS dataset page](https://mars.hku.hk/dataset.html)
- [GEODE project page](https://thisparticle.github.io/geode/) and [GEODE dataset repository](https://github.com/PengYu-Team/GEODE_dataset)

The configuration files cover R3LIVE Deg.00–02, FAST-LIVO Visual Challenge and LiDAR Degenerate, FAST-LIVO2 Bright Screen Wall, CBD Building 01 and Retail Street, GEODE sequences, and the Airy-Seeker camera variants.

## Repository layout 🧭

```text
catkin_ws/src/da_livgs_frontend/   ROS interfaces, configurations, and selected front-end components
catkin_ws/src/da_livgs_mapping/    Mapping interfaces, configurations, and selected assets
catkin_ws/src/da_livgs_mapping/config/
                                    Paper-profile mapping configurations
scripts/                            Build, run, and validation entry points
benchmarks/                         Compact source and profile metadata
docs/                               Reproduction notes and documentation assets
environment/                        Dependency notes
```

## Requirements ⚙️

- Ubuntu 20.04
- ROS Noetic
- GCC with C++17 support
- CUDA 11.7 and an NVIDIA GPU
- LibTorch 2.0.1 with CUDA 11.7
- TensorRT 8.6
- OpenCV 4.7, PCL 1.13, Ceres 2, Eigen, and yaml-cpp
- Python 3 with NumPy

The build scripts use versioned dependencies under `/home/yt/Libraries` by default. Change the paths below when the local installation uses another directory.

```bash
source /opt/ros/noetic/setup.bash
export DA_LIVGS_DEPENDENCY_ROOT=/home/yt/Libraries
export CUDA_HOME=$DA_LIVGS_DEPENDENCY_ROOT/cuda-11.7
export Torch_DIR=$DA_LIVGS_DEPENDENCY_ROOT/libtorch-2.0.1-cu117/share/cmake/Torch
export TENSORRT_ROOT=$DA_LIVGS_DEPENDENCY_ROOT/TensorRT-8.6.1.6
export GLM_INCLUDE_DIR=$DA_LIVGS_DEPENDENCY_ROOT/glm-0.9.9.8
export OpenCV_DIR=$DA_LIVGS_DEPENDENCY_ROOT/opencv/opencv-4.7.0/build
export PCL_DIR=$DA_LIVGS_DEPENDENCY_ROOT/pcl-1.13.1/install/share/pcl-1.13
export DA_LIVGS_CMAKE_ARGS="-DCeres_DIR=$DA_LIVGS_DEPENDENCY_ROOT/ceres-2.0.0/install/lib/cmake/Ceres -DLIVOX_SDK_ROOT=$DA_LIVGS_DEPENDENCY_ROOT/livox-sdk-2.3.0/install"
```

## Prepare SPNet 🔩

The complete mapping release uses TensorRT engines for SPNet. Download `Large_300.pth` from the [upstream model distribution](https://drive.google.com/file/d/11dujPvi4L4pKLEXytXK0mEmPBNQDqgEak/view?pli=1) and place it in `catkin_ws/src/da_livgs_mapping/ckpt/`.

Create the documented SPNet environment, export both ONNX models, and build the TensorRT engines.

```bash
cd catkin_ws/src/da_livgs_mapping/ckpt
./setup_spnet.sh
./export_onnx.sh
DA_LIVGS_DEPENDENCY_ROOT=/home/yt/Libraries ./build_trt.sh
```

The generated model files stay ignored by Git. They are required only for running the mapping node.

## Build 🔧

The current pre-acceptance snapshot does not contain the complete implementation required for a full build. The commands below document the build workflow for the complete source release.

```bash
cd /home/yt/Algorithm/DA-LIVGS
./scripts/build.sh
source catkin_ws/devel/setup.bash
```

Use `DA_LIVGS_BUILD_JOBS=1` or `DA_LIVGS_BUILD_JOBS=2` on machines with limited memory.

## Run ▶️

After the complete source release is available, start the mapping node first and then start the front end in a second terminal. The following example uses the FAST-LIVO2 CBD Building 01 sequence.

```bash
./scripts/run_mapping.sh \
  --config config/da_livgs_fastlivo2_balanced.yaml \
  --output /tmp/da_livgs_runs/cbd
```

```bash
./scripts/run_odometry.sh \
  --config /config/da_livgs_fastlivo2.yaml \
  --bag /path/to/CBD_Building_01.bag \
  --rviz false
```

Use the matching front-end and mapping configurations for R3LIVE, FAST-LIVO, FAST-LIVO2, GEODE, or Airy-Seeker sequences. The mapping process writes the Gaussian map and held-out rendering metrics to the directory passed with `--output`.

Short runs are useful for checking topic connections and resource setup.

```bash
./scripts/run_odometry.sh \
  --config /config/da_livgs_fastlivo2.yaml \
  --bag /path/to/CBD_Building_01.bag \
  --start 0 \
  --duration 10 \
  --rviz false
```

## Validation ✅

Validation is enabled for the complete source release and checks the mapping end-of-stream marker, finite metrics, the Gaussian map, and the per-view evaluation output.

```bash
python3 scripts/validate_run.py /tmp/da_livgs_runs/cbd
```

## Paper figures and main tables 📊

The following figures and tables are the complete versions used in the current manuscript. The numerical values follow the paper-profile configuration recorded in [`benchmarks/final_profile_results.json`](benchmarks/final_profile_results.json). `F` denotes an unsuccessful run or a result rejected by the evaluation checks.

### Figure 1. Comprehensive performance overview

<p align="center">
  <img src="docs/assets/paper/figure_01_overview.png" alt="Comprehensive performance overview of DA-LIVGS" width="100%" />
</p>

### Figure 2. DA-LIVGS framework

<p align="center">
  <img src="docs/assets/paper/figure_02_framework.png" alt="DA-LIVGS system framework" width="100%" />
</p>

### Figure 7. Public-sequence rendering comparison

<p align="center">
  <img src="docs/assets/paper/figure_07_public_rendering.png" alt="Cross-method rendering comparison on public sequences" width="100%" />
</p>

### Figure 8. Cross-scene rendering comparison

<p align="center">
  <img src="docs/assets/paper/figure_08_cross_scene.png" alt="Cross-scene rendering comparison between local G-LIC2 and DA-LIVGS" width="100%" />
</p>

### Table II. GEODE ATE RMSE in metres

| Sequence | Align. | FAST-LIO2* | DLIO* | LIO-SAM* | LVI-SAM* | R3LIVE | FAST-LIVO2 | GS-LIVM | G-LIC2 | DA-LIVGS |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Flat Smooth | SE(3) | F | F | F | F | 2.857 | 15.960 | F | 2.785 | 0.456 |
| Offroad7 | SE(3) | 0.160 | 5.710 | F | 1.110 | 7.254 | 33.154 | 0.261 | 0.124 | 0.124 |
| Tunneling1 | Position | 1.160 | 8.510 | 0.330 | 35.400 | 1.910 | 0.321 | 0.351 | 0.426 | 0.458 |
| Tunneling2 | Position | 1.880 | 15.430 | 3.840 | 2.100 | 0.955 | 7.628 | F | 2.059 | 2.061 |
| Tunneling3 | Position | 0.190 | 2.630 | 0.280 | 0.240 | 75.940 | 24.106 | 0.187 | 0.143 | 0.137 |
| Tunneling4 | Position | 0.150 | 5.740 | 1.280 | 0.350 | 111.312 | 0.182 | 0.258 | 0.175 | 0.175 |
| Tunneling5 | Position | 0.270 | 2.480 | 14.770 | 0.170 | 3.322 | 87.536 | F | 0.128 | 0.118 |

`*` Reference results from the GEODE benchmark. The complete paper applies bold and underline styling for the best and second-best comparable values.

### Table IV. Public-sequence rendering comparison

Values are reported as `PSNR / SSIM / LPIPS`.

| Sequence | MonoGS* | Co-SLAM* | MM3DGS* | Gaussian-LIC* | G-LIC2 | DA-LIVGS |
| --- | --- | --- | --- | --- | --- | --- |
| R3LIVE Deg. 00 | 14.59 / 0.460 / 0.624 | 14.42 / 0.286 / 0.810 | 19.35 / 0.698 / 0.212 | 21.94 / 0.777 / 0.171 | 22.85 / 0.786 / 0.170 | 25.72 / 0.840 / 0.107 |
| R3LIVE Deg. 01 | 14.66 / 0.438 / 0.692 | 14.88 / 0.267 / 0.822 | 18.57 / 0.621 / 0.277 | 22.80 / 0.787 / 0.169 | 23.46 / 0.791 / 0.168 | 24.82 / 0.813 / 0.124 |
| LiDAR Degenerate | 25.44 / 0.779 / 0.645 | 23.59 / 0.622 / 0.496 | 28.58 / 0.828 / 0.157 | 30.09 / 0.829 / 0.155 | 30.39 / 0.832 / 0.137 | 31.48 / 0.838 / 0.091 |
| Visual Challenge | 15.36 / 0.563 / 0.674 | 15.96 / 0.365 / 0.711 | 17.62 / 0.712 / 0.240 | 23.26 / 0.821 / 0.162 | 23.69 / 0.826 / 0.148 | 26.56 / 0.856 / 0.118 |
| CBD Building 01 | 17.11 / 0.630 / 0.640 | 18.16 / 0.508 / 0.644 | 22.13 / 0.812 / 0.126 | 25.16 / 0.851 / 0.104 | 25.32 / 0.851 / 0.101 | 28.18 / 0.885 / 0.063 |

`*` Results reported by Lang et al. Higher PSNR and SSIM and lower LPIPS are better. The complete paper applies its original best-value styling.

### Table V. Loss-held-out rendering on GEODE and campus sequences

Values are reported as `PSNR / SSIM / LPIPS`. Each method builds its map along its own estimated trajectory.

| Dataset | Sequence | GS-LIVM | G-LIC2 | DA-LIVGS |
| --- | --- | --- | --- | --- |
| GEODE | Flat Smooth | F | 24.67 / 0.665 / 0.254 | 27.55 / 0.699 / 0.195 |
| GEODE | Offroad7 | 15.81 / 0.729 / 0.366 | 25.88 / 0.765 / 0.272 | 26.22 / 0.762 / 0.264 |
| GEODE | Tunneling1 | 20.15 / 0.650 / 0.413 | 25.88 / 0.740 / 0.230 | 28.00 / 0.743 / 0.194 |
| GEODE | Tunneling2 | F | 25.93 / 0.700 / 0.253 | 27.01 / 0.702 / 0.203 |
| GEODE | Tunneling3 | 19.52 / 0.599 / 0.489 | 25.39 / 0.704 / 0.251 | 27.30 / 0.713 / 0.198 |
| GEODE | Tunneling4 | 23.31 / 0.667 / 0.420 | 24.69 / 0.680 / 0.259 | 26.02 / 0.676 / 0.225 |
| GEODE | Tunneling5 | F | 25.71 / 0.690 / 0.240 | 26.33 / 0.685 / 0.206 |
| Self-collected campus | Field | F | 19.38 / 0.750 / 0.355 | 20.76 / 0.752 / 0.314 |
| Self-collected campus | Slope | 14.43 / 0.623 / 0.464 | 20.69 / 0.668 / 0.354 | 21.38 / 0.666 / 0.321 |
| Self-collected campus | Trees | 15.06 / 0.588 / 0.406 | 17.87 / 0.616 / 0.295 | 18.15 / 0.615 / 0.285 |

The full machine-readable profile and per-view hashes remain in `benchmarks/final_profile_results.json`. The same file records the current manuscript campus rows under `manuscript_table_scope`, which use the right-camera frontend configuration `da_livgs_airy_right.yaml`; the older hashed audit records are preserved unchanged.

## Citation 📄

The DA-LIVGS paper is currently under review. The formal citation will be added after acceptance.

## Acknowledgements 🙏

Our work builds on [Gaussian-LIC2](https://xingxingzuo.github.io/gaussian_lic2/). We thank the authors and maintainers of [WildGaussians](https://github.com/jkulhanek/wild-gaussians), [GEODE](https://github.com/PengYu-Team/GEODE_dataset), [FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2), [R3LIVE](https://github.com/ziv-lin/r3live), and [DALI-SLAM](https://github.com/DCSI2022/DALI_SLAM) for their ideas, implementations, datasets, and public resources.

## License 📜

DA-LIVGS is released under the GNU General Public License v3 or later. See [LICENSE](LICENSE).
