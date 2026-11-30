# Speculative Action Generation for World Action Models

**Lingkun&nbsp;Xiu**<sup>1</sup> · **Xiaobo&nbsp;Wang**<sup>2,3,†</sup> · **Bingwen&nbsp;Wei**<sup>1</sup> · **Ruoyu&nbsp;Zhao**<sup>4</sup> · **Jiahong&nbsp;Ning**<sup>5</sup> · **Maoqing&nbsp;Li**<sup>6</sup> · **Renquan&nbsp;Wan**<sup>6</sup> · **Xiao-Ping&nbsp;Zhang**<sup>1</sup> · **Jincheng&nbsp;Yu**<sup>1</sup> · **Xinlei&nbsp;Chen**<sup>1,†</sup>

<sup>1</sup> Tsinghua University · <sup>2</sup> Shenzhen University of Advanced Technology · <sup>3</sup> Sangfor Technologies Inc.<br>
<sup>4</sup> City University of Hong Kong · <sup>5</sup> Infinigence AI · <sup>6</sup> AGIBot

† Corresponding authors.

[![Paper arXiv](https://img.shields.io/badge/Paper-arXiv-b31b1b)](https://arxiv.org/abs/2611.36009) [![Project Page](https://img.shields.io/badge/Project-Page-2563eb)](https://sag-wam.github.io/)

## Table of Contents

1. [Overview](#1-overview)
2. [Implementations](#2-implementations)
3. [Results](#3-results)
4. [Acknowledgements](#4-acknowledgements)
5. [Citation](#5-citation)

## 1. Overview

**Speculative Action Generation (SAG)** is a plug-and-play acceleration framework for World Action Models (WAMs), requiring no additional training or auxiliary models. The overview figure below illustrates how SAG accelerates action generation through speculative sampling.

<p align="center">
  <img src="assets/overview.svg" width="100%" alt="Overview of SAG: drafting, parallel verification, and correction with SAG-Residual and SAG-Coupling.">
</p>

SAG provides two alternative sampling algorithms:

<table>
  <thead>
    <tr>
      <th width="160" align="left">Algorithm</th>
      <th align="left">Drafting</th>
      <th align="left">Verification</th>
      <th align="left">Correction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>SAG&#8209;Residual</strong></td>
      <td>Generates drafts using a fixed velocity reference.</td>
      <td>Verifies drafts using a local Euler residual criterion.</td>
      <td>Corrects the first rejected draft using an Euler update.</td>
    </tr>
    <tr>
      <td><strong>SAG&#8209;Coupling</strong></td>
      <td>Generates drafts using velocities reconstructed from a fixed clean action reference.</td>
      <td>Verifies drafts using the log density ratio.</td>
      <td>Corrects the first rejected draft using reflection maximal coupling.</td>
    </tr>
  </tbody>
</table>

## 2. Implementations

We provide SAG implementations for two representative WAMs, **Fast-WAM** and **Faster-WAM**. We further extend SAG to the flow-based vision-language-action model **π₀.₅**.

- **Fast-WAM**: [SAG-FastWAM](https://github.com/Griseo-Kaslana/SAG-FastWAM)
- **Faster-WAM**: [SAG-FasterWAM](https://github.com/Griseo-Kaslana/SAG-FasterWAM)
- **π₀.₅**: [SAG-openpi](https://github.com/Griseo-Kaslana/SAG-openpi)

Each implementation is maintained in a separate repository, and submodules are automatically updated from their respective `main` branches every 30 minutes. Follow the corresponding README for installation, model preparation, and evaluation.

SAG requires no additional training and uses the original pretrained model weights. We retain the upstream training code for users who wish to train or fine-tune the base models.

## 3. Results

All evaluations are conducted on NVIDIA H100 GPUs for LIBERO and LIBERO-Plus and NVIDIA A800 GPUs for RoboTwin 2.0. We report average success rates and mean action generation latencies, with speedups relative to each model's original sampler. For each model, all methods use the same weights and evaluation seeds.

### 3.1 LIBERO

<table>
  <thead>
    <tr>
      <th align="left">Model</th>
      <th align="left">Sampling method</th>
      <th align="left">Success rate (%) &uarr;</th>
      <th align="left">Action latency (ms) &darr;</th>
      <th align="left">Speedup &uarr;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>Fast-WAM</strong></td>
      <td align="left">Baseline</td>
      <td align="left">96.70</td>
      <td align="left">282.88</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">97.05</td>
      <td align="left">127.17</td>
      <td align="left"><strong>2.22×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">96.85</td>
      <td align="left">139.85</td>
      <td align="left"><strong>2.02×</strong></td>
    </tr>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>Faster-WAM</strong></td>
      <td align="left">Baseline</td>
      <td align="left">98.85</td>
      <td align="left">204.88</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">98.95</td>
      <td align="left">101.38</td>
      <td align="left"><strong>2.02×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">98.85</td>
      <td align="left">108.56</td>
      <td align="left"><strong>1.89×</strong></td>
    </tr>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>π₀.₅</strong></td>
      <td align="left">Baseline</td>
      <td align="left">96.60</td>
      <td align="left">140.04</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">96.60</td>
      <td align="left">63.34</td>
      <td align="left"><strong>2.21×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">96.95</td>
      <td align="left">94.40</td>
      <td align="left"><strong>1.48×</strong></td>
    </tr>
  </tbody>
</table>

### 3.2 LIBERO-Plus

<table>
  <thead>
    <tr>
      <th align="left">Model</th>
      <th align="left">Sampling method</th>
      <th align="left">Success rate (%) &uarr;</th>
      <th align="left">Action latency (ms) &darr;</th>
      <th align="left">Speedup &uarr;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>Fast-WAM</strong></td>
      <td align="left">Baseline</td>
      <td align="left">49.14</td>
      <td align="left">280.83</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">49.60</td>
      <td align="left">126.90</td>
      <td align="left"><strong>2.21×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">49.93</td>
      <td align="left">141.20</td>
      <td align="left"><strong>1.99×</strong></td>
    </tr>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>Faster-WAM</strong></td>
      <td align="left">Baseline</td>
      <td align="left">73.64</td>
      <td align="left">205.74</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">73.17</td>
      <td align="left">118.57</td>
      <td align="left"><strong>1.74×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">73.57</td>
      <td align="left">110.01</td>
      <td align="left"><strong>1.87×</strong></td>
    </tr>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>π₀.₅</strong></td>
      <td align="left">Baseline</td>
      <td align="left">84.13</td>
      <td align="left">139.03</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">84.86</td>
      <td align="left">59.72</td>
      <td align="left"><strong>2.33×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">84.13</td>
      <td align="left">82.47</td>
      <td align="left"><strong>1.69×</strong></td>
    </tr>
  </tbody>
</table>

### 3.3 RoboTwin 2.0

<table>
  <thead>
    <tr>
      <th align="left">Model</th>
      <th align="left">Sampling method</th>
      <th align="left">Success rate (%) &uarr;</th>
      <th align="left">Action latency (ms) &darr;</th>
      <th align="left">Speedup &uarr;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>Fast-WAM</strong></td>
      <td align="left">Baseline</td>
      <td align="left">90.41</td>
      <td align="left">428.95</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">90.37</td>
      <td align="left">132.53</td>
      <td align="left"><strong>3.24×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">89.75</td>
      <td align="left">201.13</td>
      <td align="left"><strong>2.13×</strong></td>
    </tr>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>Faster-WAM</strong></td>
      <td align="left">Baseline</td>
      <td align="left">90.85</td>
      <td align="left">286.41</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">91.29</td>
      <td align="left">87.52</td>
      <td align="left"><strong>3.27×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">90.66</td>
      <td align="left">120.37</td>
      <td align="left"><strong>2.38×</strong></td>
    </tr>
    <tr>
      <td rowspan="3" align="left" valign="middle"><strong>π₀.₅</strong></td>
      <td align="left">Baseline</td>
      <td align="left">46.50</td>
      <td align="left">186.14</td>
      <td align="left">1.00×</td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Residual</strong></td>
      <td align="left">53.70</td>
      <td align="left">65.16</td>
      <td align="left"><strong>2.86×</strong></td>
    </tr>
    <tr>
      <td align="left"><strong>SAG-Coupling</strong></td>
      <td align="left">45.61</td>
      <td align="left">133.68</td>
      <td align="left"><strong>1.39×</strong></td>
    </tr>
  </tbody>
</table>

## 4. Acknowledgements

- Fast-WAM: [https://github.com/yuantianyuan01/FastWAM](https://github.com/yuantianyuan01/FastWAM)
- Faster-WAM: [https://github.com/hustvl/FasterWAM](https://github.com/hustvl/FasterWAM)
- openpi: [https://github.com/Physical-Intelligence/openpi](https://github.com/Physical-Intelligence/openpi)
- Motus: [https://github.com/thu-ml/Motus](https://github.com/thu-ml/Motus)
- LIBERO: [https://github.com/Lifelong-Robot-Learning/LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)
- LIBERO-Plus: [https://github.com/sylvestf/LIBERO-plus](https://github.com/sylvestf/LIBERO-plus)
- RoboTwin: [https://github.com/RoboTwin-Platform/RoboTwin](https://github.com/RoboTwin-Platform/RoboTwin)

We thank these teams for sharing their work with the community.

## 5. Citation

If you find SAG useful for your research, please cite:

```bibtex
@misc{xiu2026speculative,
  title         = {Speculative Action Generation for World Action Models},
  author        = {Xiu, Lingkun and Wang, Xiaobo and Wei, Bingwen and Zhao, Ruoyu and Ning, Jiahong and Li, Maoqing and Wan, Renquan and Zhang, Xiao-Ping and Yu, Jincheng and Chen, Xinlei},
  year          = {2026},
  eprint        = {2611.36009},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2611.36009}
}
```
