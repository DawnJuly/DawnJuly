<p align="center">
  <a href="https://github.com/DawnJuly"><img src="assets/profile-banner.png" alt="DawnJuly — Computer Vision · Data Analysis & Optimization" width="100%" /></a>
</p>

<h1 align="center">Hi, I'm Tang HaoJun · 唐浩钧</h1>

<p align="center">
  <b>Data Analyst · Computer Vision Engineer</b><br />
  数据分析师 · 图像算法工程师
</p>

I build models and pipelines that turn data and images into decisions, from A-share valuation and stochastic power scheduling to industrial defect detection and embedded robot vision. I care about clear assumptions, reproducible pipelines, and results that can be checked.

我专注数据分析与优化、计算机视觉与端侧智能，把财务数据、电力调度和工业图像转化为可解释的模型与可复现的流程。两条主线共享同一套工作习惯：假设写清楚，流程能复现，结果能被核验。

## What I do · 我在做什么

| Direction · 方向 | Focus · 关注 |
| :--- | :--- |
| **Data analysis & optimization**<br>数据分析与优化 | Valuation screening and factor scoring · stochastic scheduling · scenario analysis<br>[Valuation-Model](https://github.com/DawnJuly/Valuation-Model) · [Mathematical-Modeling](https://github.com/DawnJuly/Mathematical-Modeling) |
| **Computer vision & edge AI**<br>计算机视觉与端侧智能 | Object detection and classification · robustness evaluation · quantized edge deployment<br>[Intelligent-Rescue-Robot](https://github.com/DawnJuly/Intelligent-Rescue-Robot) · [Thesis](https://github.com/DawnJuly/Thesis) |

## Selected work · 代表项目

### Data analysis & optimization · 数据分析与优化

#### [Valuation-Model](https://github.com/DawnJuly/Valuation-Model)

**A-share equity valuation · A 股上市企业估值**

As of **2026-12-24**, hard eligibility gates cut 120 candidates to 50 across 17 industries and 24 sub-tracks. A 13-factor score, plus leader bonuses and industry quotas, then selects 29 companies for the research pool. Financials cover 2026 Q3 with history back to 2016. The repository includes a 6-sheet Excel workbook, industry reports, modeling notes, and a Python pipeline for data collection and reproducible recalculation.

以 2026-12-24 为基准日：120 家候选公司经硬门槛筛至 50 家，覆盖 17 个行业、24 个细分赛道；再结合 13 项评分因子、真龙头加分与行业名额，29 家达到研究池入选要求。财务数据覆盖至 2026 年三季报，历史财务追溯至 2016 年。仓库交付 6 张静态表的 Excel 估值工作簿、行业报告、模型说明，以及从数据采集到测试的 Python 复算流程。

**Stack:** Python · Excel / openpyxl

#### [Mathematical-Modeling](https://github.com/DawnJuly/Mathematical-Modeling)

**Microgrid dispatch under uncertainty · 微网与外部电网电力调控**

A 2026 CUMCM Problem C study of 10-minute microgrid scheduling with 144 periods per day: a single-day linear program, a 334-day two-stage stochastic model with 9 scenarios, rolling-horizon adjustments at 0/6/12/18 h, and a tariff-volatility rerun.

2026 高教社杯全国大学生数学建模竞赛 C 题。求解程序覆盖单日确定性线性规划、全年 334 天两阶段随机规划、四个时刻的滚动时域调整与波动电价重算，并附 LaTeX 论文、图表和结果表。

**Q3 result:** total cost falls from 14,782,072.51 CNY for the fixed 0:00 plan to 14,337,999.15 CNY with rolling adjustments, a saving of 444,073.36 CNY (**3.00%**).

**Stack:** Python · NumPy · pandas · SciPy · Matplotlib · LaTeX

### Computer vision & edge AI · 计算机视觉与端侧智能

#### [Intelligent-Rescue-Robot](https://github.com/DawnJuly/Intelligent-Rescue-Robot)

**Robot vision and pick localization · 救援机器人视觉与抓取定位**

Two generations of the vision subsystem: an OpenMV + Lab color-threshold prototype, then an 8-class YOLOv8 detector exported to ONNX and quantized with nncase for the CanMV K230 NPU. The repository includes dataset preparation, training, quantization, UART communication, and the on-device state machine.

两代方案从 OpenMV 颜色阈值起步，升级为 8 类 YOLOv8：经 ONNX 导出、nncase PTQ uint8 量化后部署到 CanMV K230，并配合 ROI 规则、串口通信与端侧状态机。

**Deployment:** 3.25 MB kmodel · 640×640 input · uint8 · confidence 0.75 / NMS 0.75 · target classes: Red, Blue, Yellow, Black, RedSafe, BlueSafe, RedHome, BlueHome.

**Stack:** PyTorch · OpenCV · YOLOv8 · ONNX · nncase · CanMV K230 · OpenMV

#### [Thesis](https://github.com/DawnJuly/Thesis)

**Container surface defect detection · 集装箱表面残损检测 — research in progress**

Work in progress. Research code and a reproducibility audit for dent, hole, and rust detection: EfficientNet / ResNet-50 classifiers, a YOLOv8l baseline with EfficientNet-B4, BiFPN, and CBAM experiments, plus robustness and efficiency evaluation.

项目仍在进行中：围绕凹陷、破洞、锈蚀三类缺陷，整理分类与检测实验（EfficientNet、ResNet-50、YOLOv8l、BiFPN、CBAM），并核对数据、评估记录和论文表述。

**Status:** draft results remain unverified; the repository documents known evaluation gaps rather than claiming validated benchmark numbers.

**Stack:** PyTorch · Ultralytics · OpenCV · scikit-learn · LaTeX

## Toolkit · 技术栈

**Data analysis & optimization · 数据分析与优化**

![data: Python](https://img.shields.io/badge/data-Python-A16207?style=flat-square&labelColor=172033) ![data: pandas](https://img.shields.io/badge/data-pandas-A16207?style=flat-square&labelColor=172033) ![data: NumPy](https://img.shields.io/badge/data-NumPy-A16207?style=flat-square&labelColor=172033) ![data: SciPy](https://img.shields.io/badge/data-SciPy-A16207?style=flat-square&labelColor=172033) ![data: SQL](https://img.shields.io/badge/data-SQL-A16207?style=flat-square&labelColor=172033) ![data: Power BI](https://img.shields.io/badge/data-Power%20BI-A16207?style=flat-square&labelColor=172033) ![data: Excel](https://img.shields.io/badge/data-Excel-A16207?style=flat-square&labelColor=172033)

**Computer vision & edge AI · 计算机视觉与端侧智能**

![vision: PyTorch](https://img.shields.io/badge/vision-PyTorch-0F766E?style=flat-square&labelColor=172033) ![vision: OpenCV](https://img.shields.io/badge/vision-OpenCV-0F766E?style=flat-square&labelColor=172033) ![vision: YOLO](https://img.shields.io/badge/vision-YOLO-0F766E?style=flat-square&labelColor=172033) ![vision: ONNX](https://img.shields.io/badge/vision-ONNX-0F766E?style=flat-square&labelColor=172033) ![vision: nncase](https://img.shields.io/badge/vision-nncase-0F766E?style=flat-square&labelColor=172033) ![vision: CanMV K230](https://img.shields.io/badge/vision-CanMV%20K230-0F766E?style=flat-square&labelColor=172033) ![vision: OpenMV](https://img.shields.io/badge/vision-OpenMV-0F766E?style=flat-square&labelColor=172033)

**Also in my toolkit:** Hive · Spark SQL · DAX · Tableau · Power Query.

<p align="center">
  <a href="https://github.com/DawnJuly?tab=repositories"><b>Explore all repositories · 查看全部仓库</b></a>
</p>

<p align="center"><sub>Project figures follow each repository's README as reviewed on 2026-12-24 · 数字以各仓库公开说明为准。</sub></p>
