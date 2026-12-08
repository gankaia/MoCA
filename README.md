# MoCA

## Who Leads Now? Token-Level Modality Arbitration for Chart-to-Code Generation

Official project repository for **Who Leads Now? Token-Level Modality Arbitration for Chart-to-Code Generation**.

**Authors:** Qinghao Fu, Yarong Wang, Shunlei Ning, Yilin Wang, Shunwen Bai, Xinda Wang, Jiaotuan Wang, Yinan Nie, and Wei Zhou.

## Code Availability

**The code will be released soon. Stay tuned!**

This repository currently provides an introduction to the project. The implementation is being prepared for public release.

## Overview

**MoCA (Mixture of Cross-modal Arbitration)** is a framework for chart-to-code generation that coordinates visual understanding and code generation to produce executable plotting code from chart images.

- **Cross-modal Arbitration Block (CAB):** maintains separate visual and code branches initialized from the feed-forward networks of Qwen2.5-VL-7B and Qwen2.5-Coder-7B, respectively.
- **Token-level arbitration:** a lightweight Arbiter predicts branch weights from the hidden representation for each token at every layer, adapting their contributions to the input and generation context.
- **Two-stage training:** supervised fine-tuning on self-distilled Snippet-of-Thought (SoT) trajectories, followed by Group Relative Policy Optimization (GRPO) with process-level and outcome-level rewards.

MoCA is evaluated on **ChartMimic**, **Plot2Code**, and **ChartX**.
