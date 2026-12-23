# 第 2 周：EEG 特征工程——从 DEAP 到 DE 特征

> 本周约 14 小时。完成后：把所有 32 个被试的 DEAP 变成可训练的 DE 特征。

## 阅读

- [ ] MNE 官方 Tutorials：Preprocessing（滤波、重采样）与 Epochs（切分、事件）两篇：https://mne.tools/stable/auto_tutorials/index.html
- [ ] Koelstra et al., 2012, IEEE Trans. Affective Computing：*DEAP: A Database for Emotion Analysis Using Physiological Signals*（重点：数据采集、预处理、标签）：https://ieeexplore.ieee.org/document/5871728
- [ ] Zheng & Lu, 2015, IEEE Trans. Autonomous Mental Development：*Investigating Critical Frequency Bands and Channels for EEG-based Emotion Recognition with Deep Neural Networks*（SEED 论文，读全文）：https://weilongzheng.github.io/publication/zheng2015investigating/

## 实践

- [ ] 用 `pickle.load(open('s01.dat','rb'), encoding='latin1')` 读取 `s01.dat`–`s32.dat`，确认 `data` 是 40 试次 × 40 通道 × 8064 点，`labels` 是 40 × 4（valence、arousal、dominance、liking，1–9 分）
- [ ] 只取前 32 个 EEG 通道；丢弃前 3 秒基线（采样点 384:8064），保留 60 秒
- [ ] 记住：DEAP 已经做过 4–45 Hz 带通、去 EOG、降采样到 128 Hz——不要再重复滤波
- [ ] 4 秒窗、2 秒步长切分：每试次 29 个窗（每被试 40 × 29 = 1160 个窗）
- [ ] 按 SEED 论文计算 DE 特征：θ 4–8、α 8–13、β 13–30、γ 30–45 Hz 四个频段 → 四阶 Butterworth 带通 → 方差 σ² → DE = ½·ln(2πeσ²)；每窗 32 × 4 = 128 维
- [ ] 标签二值化：valence、arousal 各以 5 为界（>5 为 1，<5 为 0，=5 丢弃）
- [ ] 保存 `deap_windows.npz`：`X`(N×128)、`y_val`、`y_aro`、`subject`、`trial`

## 交付

- [ ] `week2_deap_features.ipynb`
- [ ] `deap_windows.npz`
- [ ] 一页数据笔记：数据形状、通道顺序、标签含义、窗口数

## 自测

- [ ] 为什么用 4 秒窗 + 2 秒步长，而不是整段 60 秒一个样本？
- [ ] DE 特征是什么？为什么情绪识别常用它？
- [ ] 如果同一试次的窗同时出现在训练集和测试集里，会发生什么？
