# 第 4 周：EEGNet + 读组里论文 + 写复现笔记

> 本周约 14 小时。完成后：一份能直接当邮件附件的《复现笔记》+ 清干净的仓库。

## 阅读

- [ ] Lawhern et al., 2018, Journal of Neural Engineering：*EEGNet: a Compact Convolutional Neural Network for EEG-based Brain–Computer Interfaces*（全文）：https://doi.org/10.1088/1741-2552/aace8c
- [ ] Liu et al., 2024, NeurIPS：*EEG2Video: Towards Decoding Dynamic Visual Perception from EEG Signals*（Abstract、Introduction、Figure 1、Method 概览、Limitations）：https://openreview.net/forum?id=RfsfRn9OFd
- [ ] braindecode 官方文档的 EEGNet example 页面：https://braindecode.org

## 实践

- [ ] `pip install braindecode`；把第 2 周的窗（32 通道 × 512 点，128 Hz）做成 PyTorch Dataset
- [ ] 用 braindecode 的 EEGNet（类名 `EEGNetv4`，旧版叫 `EEGNet`；`n_chans=32, n_times=512, sfreq=128, n_outputs=2`）
- [ ] 只跑前 8 个被试（s01–s08），与第 3 周相同的 5 折分组；valence、arousal 各跑一遍
- [ ] 训练设置：batch 32、Adam、lr 1e-3、30 epoch；记录每折 accuracy、F1
- [ ] 做对比表：s01–s08 上，SVM vs EEGNet 的 accuracy / F1
- [ ] 画训练曲线、混淆矩阵
- [ ] 写 2 页《复现笔记》PDF：背景（SEED / DEAP / DE / EEGNet 各一句）、数据与协议、结果表、失败与坑、3 个想问郑老师的问题
- [ ] 整理仓库：README（怎么跑）、`requirements.txt`、notebooks、`report.pdf`

## 交付

- [ ] `week4_eegnet.ipynb`
- [ ] `report.pdf`
- [ ] GitHub 仓库 `bcmi-prep` 链接
- [ ] 3 个问题（写在 report 末尾）

## 自测

- [ ] EEGNet 的三大块（temporal conv → depthwise spatial conv → separable conv + pooling）各在干什么？
- [ ] EEG2Video 解决的是什么问题？它和你的情绪识别任务差在哪？
- [ ] 如果让你给郑老师发一封邮件，你会怎么用 3 句话说清你做了什么？
