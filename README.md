# TRAJ_RNN_Seq2Seq

**PAI-SG Phase 11 `Seq2Seq LSTM` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI labels (CC BY-NC-SA 3.0): **non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| Seq2Seq LSTM | `prediction.trajectory_forecast` | supervised | from_scratch, S budget | pass | 0.157 | 4 / 5 |

## Method

LSTM encoder and autoregressive LSTM decoder on displacements. Reference: constant velocity. The loss in the table is the training ADE in metres.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Sutskever, Vinyals & Le, Sequence to sequence learning with neural networks, NeurIPS 2014

## Results

Data: KITTI tracking training labels (label_02 + oxts), world frame, 5 Hz, observe 1.4 s, predict 2.4 s; split by sequence (test 0001 0006 0008 0010 0013 0016 0018); scored agents moved >= 0.5 m while observed.

Value: skill = 1 - ADE / ADE of constant velocity (one prediction per agent; higher is better, 0 = no gain).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `tr_seq2seq` | 0.157 | 0.000 | 0.000 | 0.716 -> 0.559 | pass |
| 778 | `tr_seq2seq_s778` | 0.160 | 0.000 | 0.000 | 0.702 -> 0.566 | fail(not_converging) |
| 779 | `tr_seq2seq_s779` | 0.152 | 0.000 | 0.000 | 0.730 -> 0.559 | pass |
| 780 | `tr_seq2seq_s780` | 0.145 | 0.000 | 0.000 | 0.719 -> 0.565 | pass |
| 781 | `tr_seq2seq_s781` | 0.146 | 0.000 | 0.000 | 0.722 -> 0.561 | pass |

All 5 finished seeds: mean 0.152, range 0.145 - 0.160 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| windows_train | 842 |
| windows_test | 331 |
| agents_test | 933 |
| ade_constant_velocity | 0.6354 |
| ade_standing | 7.8572 |
| fde_constant_velocity | 1.4456 |
| params | 35458 |
| ade | 0.5359 |
| fde | 1.1988 |
| train_min | 0.4 |
| peak_vram_gb | 0.1 |

</details>

## Known failures - challengers welcome

Not every seed passed. The failed runs are published as they are:

- seed 778 (`tr_seq2seq_s778`): fail(not_converging) - last10/first10=0.806 > 0.8

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `tr_seq2seq_model.pth` (0.1 MB), SHA-256 `1d0648dd699104489faa0463f3ff5cf6ee56fc6c06671cddde6dd941f8343233`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_traj.py --model seq2seq --name tr_seq2seq
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
