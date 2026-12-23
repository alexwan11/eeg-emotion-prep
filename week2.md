# 第 2 周

这周读两篇论文（一篇 DEAP 的数据说明，一篇 SEED 的 DE 特征），然后用 DEAP 把特征做出来。大概 14 小时。

## 要看

- [ ] MNE 文档里 Preprocessing 和 Epochs 两篇：https://mne.tools/stable/auto_tutorials/index.html
- [ ] DEAP 论文：Koelstra et al., 2012, IEEE TAC，重点看数据采集、预处理和标签：https://ieeexplore.ieee.org/document/5871728
- [ ] SEED 论文：Zheng & Lu, 2015, IEEE TAMD，通读：https://weilongzheng.github.io/publication/zheng2015investigating/

## 要做

- [ ] 读 `s01.dat`：`pickle.load(open('s01.dat','rb'), encoding='latin1')`，看 data 是不是 (40, 40, 8064)，labels 是不是 (40, 4)
- [ ] 前 32 个通道是 EEG，后 8 个不是，别弄混
- [ ] 去掉前 3 秒基线（采样点 384:8064），只留 60 秒
- [ ] DEAP 已经做过 4–45 Hz 带通、去 EOG、降到 128 Hz 了，别再滤一遍
- [ ] 4 秒窗、2 秒步长切：每个试次 29 个窗，每个被试 1160 个窗
- [ ] 算 DE：θ 4–8、α 8–13、β 13–30、γ 30–45 Hz，各自四阶 Butterworth 带通后算方差，DE = ½·ln(2πeσ²)。每个窗 32×4 = 128 维
- [ ] 标签：valence 和 arousal 都按 5 分二值化，>5 记 1，<5 记 0，等于 5 的丢掉
- [ ] 存成 `deap_windows.npz`：X、y_val、y_aro、subject、trial
- [ ] 把 data 形状、通道顺序、标签、窗口数写成一页笔记

## 做完应该有

- [ ] `week2_deap_features.ipynb`
- [ ] `deap_windows.npz`
- [ ] 一页数据笔记

## 顺便想一下

- [ ] 为什么要切 4 秒的窗，整段 60 秒不行吗
- [ ] DE 到底是什么，为什么情绪识别都用它
- [ ] 同一个试次的窗要是同时出现在训练和测试里会怎么样
