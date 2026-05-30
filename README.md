# RAMS: Mechanism-State Residual Operators for Wearable IMTS Forecasting

[![ICDM](https://img.shields.io/badge/ICDM'26-RAMS-blue)](https://arxiv.org/)  [![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)  [![PyTorch](https://img.shields.io/badge/PyTorch-2.6.0-blue)](https://pytorch.org/)  ![License](https://img.shields.io/badge/License-MIT-green)

This is the official PyTorch implementation of **RAMS** from the paper:

> **RAMS: Mechanism-State Residual Operators for Wearable IMTS Forecasting**  
> ICDM 2026

If you find this project helpful, please give it a ⭐ Star!

## Overview

RAMS introduces **Mechanism-State Residual Operators** that augment any backbone forecaster with learned observation-mechanism summaries. The key innovation is a lightweight **Mechanism-Channel Operating Residual (MCOR)** wrapper that:

1. Encodes per-variable reliability summaries from the observation history
2. Applies a gating mechanism to modulate residual corrections
3. Works in a channel-independent fashion, making it applicable to any multivariate model

## Key Features

- **Plug-and-Play**: RAMS can be applied to augment any existing time series forecasting backbone
- **Channel-Independent Design**: Operates independently on each variable for maximum flexibility
- **Efficient**: Minimal overhead compared to the base model
- **Versatile**: Works with various backbones including tPatchGNN and KAFNet

## Installation

```bash
pip install -r requirements.txt
```

### Requirements

- Python 3.8+
- PyTorch 2.6.0+
- See `requirements.txt` for full dependencies

## Quick Start

### 1. Prepare Data

The project includes processed data for:
- **HumanActivity**
- **MHEALTH**
- **OPPORTUNITY**

For **PAMAP2**, please download separately and place in the expected location.

### 2. Run Experiments

**Main RAMS + tPatchGNN experiments:**

```bash
python code/scripts/run_icdm2026_v322_ramstpatch_final.py \
  --mode all \
  --datasets MHEALTH,OPPORTUNITY,PAMAP2 \
  --seeds 5301,5302,5303 \
  --base_epochs 4 \
  --residual_epochs 3 \
  --gpu_id 0
```

**Summary only (using provided results):**

```bash
python code/scripts/run_icdm2026_v322_ramstpatch_final.py \
  --mode summary \
  --datasets MHEALTH,OPPORTUNITY,PAMAP2 \
  --seeds 5301,5302,5303
```

## Project Structure

```
.
├── code/                    # Main source code
│   ├── models/              # Model implementations
│   │   ├── MCORWrapper.py   # RAMS mechanism-state residual operator
│   │   ├── KAFNet.py        # KAFNet backbone
│   │   └── tPatchGNN.py     # tPatchGNN backbone
│   ├── scripts/             # Experiment scripts
│   ├── data/                # Data loaders and preprocessing
│   └── utils/               # Utility functions
├── paper_snapshot/           # Paper source (LaTeX)
├── results/                 # Experiment results and logs
└── commands/                # Convenience scripts
```

## Citation

If you use this code in your research, please cite:

```bibtex
@article{rams2026,
  title={RAMS: Mechanism-State Residual Operators for Wearable IMTS Forecasting},
  author={Xvyuan Liu, Xiangfei Qiu, Xingjian Wu, Zhengyu Li, Chenjuan Guo, Jilin Hu, Bin Yang},
  booktitle={ICDM},
  year={2026}
}
```

## Acknowledgements

This work was partially supported by the National Natural Science Foundation of China (No.62472174) and the Fundamental Research Funds for the Central Universities.

## Contact

For questions or suggestions, feel free to open an issue or contact:

- Xvyuan Liu (xvyuanliu@stu.ecnu.edu.cn)
- Xiangfei Qiu (xfqiu@stu.ecnu.edu.cn)
- Xingjian Wu (xjwu@stu.ecnu.edu.cn)
