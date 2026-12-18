# CTRL_Classic_Stanley

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | simulated tracking (double integrator figure-8 / bicycle sine road) |
| Verdict | **pass** - works, better than the reference |
| Metric | RMS tracking error (m) = **0.1514** (reference: chance / trivial baseline = 46.9014) |
| Compute | CPU, seed 777 |


## Notes

kinematic bicycle, sine road, 1 m offset, 0.02 rad steering bias

## Method and Workshop deviations

See the docstring at the top of `code/plan_classic.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/plan_classic.py --model stanley
python - <<'EOF'
import json; print(json.load(open("runs/ctrl_stanley/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
