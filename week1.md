# 第 1 周：深度学习基础 + 第一次接触脑电

> 本周约 12 小时。完成后：能自己用 PyTorch 写出训练循环，并跑通一次 MNE 脑电教程。

## 阅读

- [ ] 《动手学深度学习》第 2 版 第 2 章 预备知识：https://zh.d2l.ai/chapter_preliminaries/index.html
- [ ] 第 3 章 线性神经网络：https://zh.d2l.ai/chapter_linear-networks/index.html
- [ ] 第 4 章 多层感知机：https://zh.d2l.ai/chapter_multilayer-perceptrons/index.html
- [ ] MNE 官方教程 Overview of MEG/EEG analysis with MNE-Python：https://mne.tools/stable/auto_tutorials/intro/10_overview.html
- [ ] SEED 数据集官网首页（知道 SEED 是什么、有哪些版本）：https://bcmi.sjtu.edu.cn/home/seed/

## 视频

- [ ] B 站“跟李沐学AI”《动手学深度学习 v2》对应第 2–4 章的视频，边看边敲

## 实践

- [ ] Day 1：装好环境（`conda create -n bcmi python=3.11 -y` → `conda activate bcmi` → `pip install -r requirements.txt`）
- [ ] Day 1：建 GitHub 仓库（本仓库）和 `log.md`，写下第一条记录
- [ ] Day 1：到 https://www.eegdeap.com 提交 DEAP 数据申请表
- [ ] 跟 d2l 第 3 章：手敲线性回归（从零实现 + 简洁实现）
- [ ] 跟 d2l 第 4 章：多层感知机训练 Fashion-MNIST，测试集 ≥ 85%，画 loss / accuracy 曲线
- [ ] 把 MNE Overview 教程复制到自己的 notebook 里跑通，能说清 raw、滤波、epoch 各是什么

## 交付

- [ ] `week1_d2l.ipynb`（线性回归 + MLP，含训练曲线）
- [ ] `week1_mne_intro.ipynb`（MNE 教程跑通）
- [ ] `log.md` 至少 5 条记录

## 自测（能用自己的话回答）

- [ ] MLP 的一次训练循环里，forward / loss / backward / step 各做什么？
- [ ] Fashion-MNIST 上的 accuracy 怎么算？为什么测试集不能参与调参？
- [ ] 脑电数据从 raw → 滤波 → epoch，数据形状发生了什么变化？
