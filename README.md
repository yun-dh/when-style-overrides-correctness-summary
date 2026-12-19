# When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models

**AAAI 2027 · AI Alignment Track**
Changhee Cho, **Donghyun Yun**, Seoyoung Park, Jay-Yoon Lee

[arXiv](https://arxiv.org/abs/2612.16238) · [Official Code](https://github.com/changhee16/when-style-overrides-correctness) · [Project Page](https://changhee16.github.io/when-style-overrides-correctness/)

> This is a personal summary page. The official implementation is in the repository linked above.

## Overview
Reward models often prefer well-styled but incorrect responses over plain but correct ones.
We show this style-over-correctness bias systematically and propose post-hoc methods that
strengthen correctness in reward model scores without retraining the reward model.

<img width="860" height="300" alt="method_overview" src="https://github.com/user-attachments/assets/f5cfd0c3-a013-4db8-a480-61bc3ceeaafb" />

## My Contributions
- Led the development of **Base+Probe**, a score-space correction method using a linear probe on frozen hidden representations
- Problem definition and experiment design
- Evaluation on RM-Bench and RewardBench2
- Paper writing and rebuttal
- Built code and factuality controlled datasets for rebuttal experiments ([Hugging Face](https://huggingface.co/datasets/Yunnnuy/rmbench-style-controlled))

## Key Results
Base+Probe (score-space correction) on four reward models:
- **RM-Bench:** improves average accuracy on all four RMs, with Hard gains of **+4.2 to +17.0 pp** while Easy drops by at most 2.3 pp.
- **RewardBench2:** **+5.35 pp** (HelpSteer3) and **+6.14 pp** (FsfairX).

```bibtex
@inproceedings{cho2027style,
  title     = {When Style Overrides Correctness: Post-Hoc Correctness
               Strengthening in Reward Models},
  author    = {Cho, Changhee and Yun, Donghyun and Park, Seoyoung and Lee, Jay-Yoon},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
