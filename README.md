# PLAN_Classic_SmacLattice

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `planning.path_motion_planning` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | simulated 6-room building |
| Verdict | **pass** - above the free straight line, at most 5 % invalid paths |
| Metric | valid path rate = **1.0** (reference: chance / trivial baseline = 0.15) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Smac State Lattice planner (Macenski et al. 2024), ROS 2 Humble package nav2_smac_planner, 5 cm / 0.5 m Ackermann primitives of the package; 60 problems, 0 paths rejected by the re-check, 0 without a path, median planning time 0.011 s, path / straight distance 1.35; 7 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ros_base.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ros_base.py --model smac_lattice
python - <<'EOF'
import json; print(json.load(open("runs/rosb_smac_lattice/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
