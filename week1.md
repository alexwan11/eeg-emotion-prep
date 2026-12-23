# 第 1 周

这周先把 PyTorch 跑熟，脑电只碰一下，知道 raw、滤波、epoch 是什么就行。大概 12 小时。

## 要看

- [ ] d2l 第 2 章 预备知识：https://zh.d2l.ai/chapter_preliminaries/index.html
- [ ] d2l 第 3 章 线性神经网络：https://zh.d2l.ai/chapter_linear-networks/index.html
- [ ] d2l 第 4 章 多层感知机：https://zh.d2l.ai/chapter_multilayer-perceptrons/index.html
- [ ] 李沐 B 站《动手学深度学习 v2》第 2–4 章对应的视频，边看边敲
- [ ] MNE 的 Overview 教程：https://mne.tools/stable/auto_tutorials/intro/10_overview.html
- [ ] 扫一眼 SEED 官网：https://bcmi.sjtu.edu.cn/home/seed/ ，知道 SEED 是什么

## 要做

- [ ] 第一天：把环境装好（见 README），顺便去 https://www.eegdeap.com 申请 DEAP 数据
- [ ] 第一天：在 `log.md` 写第一条
- [ ] 照 d2l 第 3 章手敲线性回归，从零写一遍，再用 nn 写一遍
- [ ] 照第 4 章训练 Fashion-MNIST 的 MLP，测试集到 85% 以上，画 loss 和 accuracy
- [ ] 把 MNE 那个 Overview 教程复制到自己 notebook 跑一遍
- [ ] 跑完能说清楚：raw 长什么样，滤波改了什么，切成 epoch 后数据变成什么形状

## 做完应该有

- [ ] `week1_d2l.ipynb`
- [ ] `week1_mne_intro.ipynb`
- [ ] `log.md` 至少 5 条

## 顺便想一下

- [ ] 训练循环里 forward、loss、backward、step 分别做了什么
- [ ] 为什么测试集不能拿来调参
