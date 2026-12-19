# Reproduction notes

This pre-acceptance snapshot records the interfaces, configurations, benchmark metadata, and evaluation conventions used by DA-LIVGS while withholding the complete implementation. It is suitable for inspecting the paper profile and preparing the ROS environment. It does not provide an end-to-end reproduction from the checked-out source. The complete source tree will be released after paper acceptance.

The paper pipeline uses two ROS nodes. The front end publishes synchronized sensor packets, pose feedback, and degradation status. The mapping node consumes these messages and writes the Gaussian map and held-out rendering metrics. The mapping implementation required for that pipeline is intentionally omitted from this snapshot.

## Source provenance

- Front-end snapshot `7d819d8`
- Mapping snapshot `d628789`
- Livox driver snapshot `638e47994bdf9bbe64888eb6cbd6d04167bacc0c`
- Paper metrics `benchmarks/final_profile_results.json`

## Paper profile

The configuration metadata corresponds to the final paper profile. Use these values when comparing the checked-out configuration files with the reported results.

| Parameter | Value |
| --- | ---: |
| `appearance_residual_scale` | `0.48` |
| `appearance_factor_rank` | `16` |
| `appearance_gaussian_feature_dimension` | `16` |
| `appearance_embedding_dimension` | `16` |
| `appearance_hidden_dimension` | `64` |
| `appearance_knot_interval_frames` | `10` |
| `appearance_gaussian_fourier_frequencies` | `0` |
| `sh_degree` | `1` |
| `random_seed` | `12345` |

## SPNet engines

The complete mapping release loads `spnet_480_640.engine` or `spnet_512_640.engine` from `catkin_ws/src/da_livgs_mapping/ckpt/`. These generated files are excluded from the repository. The complete release will document the SPNet conversion workflow together with the full mapping implementation.

## Dataset mapping

The wrapper commands below document the command-line interface that will be used by the complete release. They are included for configuration and environment inspection and cannot complete a full run from this snapshot. For the self-collected campus rows in the current manuscript, the complete release uses `--config /config/da_livgs_airy_right.yaml` for the right-camera calibration.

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

## Checks

The benchmark JSON is a paper-profile reference. Compare it only after matching the bag, calibration, frame split, seed, and machine settings in the complete release. The README includes the complete paper figures and main tables so that the reported values can be inspected while the source release is pending.
