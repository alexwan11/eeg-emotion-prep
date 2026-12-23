# 第 2 周

这周读两篇论文（DEAP 的数据说明、SEED 的 DE 特征），把 MNE 跑一遍，然后用 DEAP 把特征做出来。大概 14–16 小时。

## 要看

- [ ] MNE 的 Overview 教程：https://mne.tools/stable/auto_tutorials/intro/10_overview.html
- [ ] MNE 文档里 Preprocessing 和 Epochs 两篇：https://mne.tools/stable/auto_tutorials/index.html
- [ ] DEAP 论文 Koelstra et al., 2012, IEEE TAC，重点看数据采集、预处理、标签：https://ieeexplore.ieee.org/document/5871728
- [ ] SEED 论文 Zheng & Lu, 2015, IEEE TAMD，重点看数据、DE 特征、实验：https://doi.org/10.1109/TAMD.2015.2431497

## 要做

- [ ] 先跑 MNE Overview，能说清 raw、滤波、epoch 是什么
- [ ] 读 `s01.dat`：`pickle.load(open('s01.dat','rb'), encoding='latin1')`，确认 data 形状是 (40, 40, 8064)，labels 形状是 (40, 4)
- [ ] 前 32 个通道是 EEG，后 8 个不是
- [ ] 去掉前 3 秒基线（采样点 384:8064），留 60 秒
- [ ] DEAP 已经做过 4–45 Hz 带通、去 EOG、降到 128 Hz，别再滤一遍
- [ ] 4 秒窗、2 秒步长切：每个试次 29 个窗，每个被试 1160 个窗
- [ ] 算 DE：θ 4–8、α 8–13、β 13–30、γ 30–45 Hz，各自四阶 Butterworth 带通 → 方差 → DE = ½·ln(2πeσ²)；每窗 32×4 = 128 维
- [ ] 标签二值化：valence、arousal 都按 5 分界（>5 为 1，<5 为 0，=5 丢掉）
- [ ] 存 `deap_windows.npz`：X、y_val、y_aro、subject、trial
- [ ] 写一页数据笔记：形状、通道顺序、标签、窗口数

## 做完应该有

- [ ] `week2_deap_features.ipynb`
- [ ] `deap_windows.npz`
- [ ] 一页数据笔记

## 顺便想一下

- [ ] 为什么切 4 秒窗，整段 60 秒不行吗
- [ ] DE 是什么，为什么情绪识别常用它
- [ ] 同一试次的窗同时出现在训练集和测试集会怎样
