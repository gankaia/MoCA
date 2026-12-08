<div align="center">

<h1>MoCA</h1>

<h3>Who Leads Now?<br>Token-Level Modality Arbitration for Chart-to-Code Generation</h3>

<p>
Qinghao Fu, Yarong Wang, Shunlei Ning, Yilin Wang, Shunwen Bai,<br>
Xinda Wang, Jiaotuan Wang, Yinan Nie, and Wei Zhou
</p>

[![arXiv](https://img.shields.io/badge/arXiv-2608.15510-b31b1b.svg)](https://arxiv.org/abs/2608.15510)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-orange.svg)](#-code-availability)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](./LICENSE)

**[Read the Paper](https://arxiv.org/abs/2608.15510) · [Download PDF](https://arxiv.org/pdf/2608.15510) · [Citation](#-citation)**

</div>

---

## 🚀 Code Availability

> **The code will be released soon. Stay tuned!**

This repository currently provides an introduction to the project. The implementation is being prepared for public release.

---

## 📖 Overview

Official project repository for **[Who Leads Now? Token-Level Modality Arbitration for Chart-to-Code Generation](https://arxiv.org/abs/2608.15510)**.

**MoCA (Mixture of Cross-modal Arbitration)** is a framework for chart-to-code generation that coordinates visual understanding and code generation to produce executable plotting code from chart images.

| Component | Key idea |
| :--- | :--- |
| 🧩 **Cross-modal Arbitration Block** | Separate visual and code branches initialized from the FFNs of Qwen2.5-VL-7B and Qwen2.5-Coder-7B. |
| ⚖️ **Token-level Arbiter** | Predicts branch weights for each token at every layer, adapting to the input and generation context. |
| 🎯 **Two-stage Training** | SFT on self-distilled Snippet-of-Thought trajectories, followed by GRPO with process-level and outcome-level rewards. |

MoCA is evaluated on **ChartMimic**, **Plot2Code**, and **ChartX**.

---

## 📝 Citation

If you find this work useful, please consider citing our paper:

```bibtex
@misc{fu2026wholeadsnow,
  title         = {Who Leads Now? Token-Level Modality Arbitration for Chart-to-Code Generation},
  author        = {Qinghao Fu and Yarong Wang and Shunlei Ning and Yilin Wang and Shunwen Bai and Xinda Wang and Jiaotuan Wang and Yinan Nie and Wei Zhou},
  year          = {2026},
  eprint        = {2608.15510},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2608.15510}
}
```

---

<div align="center">

**MoCA · Mixture of Cross-modal Arbitration**

</div>
