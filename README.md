# 寒假 4 周：脑电情绪识别

用 4 周时间自己把“脑电情绪识别”这条线走一遍：从 DEAP 数据到 DE 特征，再到 SVM 和 EEGNet，最后写两页自己的复现记录。

每周一个文件，做完一项就把 `[ ]` 改成 `[x]`。

- [ ] [第 1 周](week1.md)：PyTorch 基础
- [ ] [第 2 周](week2.md)：读论文，把 DEAP 做成 DE 特征
- [ ] [第 3 周](week3.md)：SVM 分类，被试内 + 跨被试
- [ ] [第 4 周](week4.md)：EEGNet，对比，写复现记录

## 这 4 周能做到什么

- 用 PyTorch 自己写训练循环，训得动 MLP 和 CNN
- 读懂 DEAP、SEED 论文里关于数据、特征、实验的部分
- 自己写出：读数据 → 切窗 → DE 特征 → 分类的整条流水线
- 做对两种评估：被试内按 trial 分组 5 折；跨被试留一被试
- 跑通 EEGNet，拿到和 SVM 的对比结果
- 写一份两页的复现记录：数据、方法、结果、踩的坑

做不到的：发论文、刷 SOTA、复现 EEG2Video 那种完整大模型、自己提出新课题。先把流程走顺，比“做出成果”现实。

## 环境

数据用 DEAP，第一天先去 https://www.eegdeap.com 填表申请。

```bash
conda create -n eeg python=3.11 -y
conda activate eeg
pip install -r requirements.txt
```

每天学完在 `log.md` 记几行。卡住超过一小时就先查官方文档，再把问题和解法写下来。

## 最后要有的东西

- [ ] `week1_d2l.ipynb`：线性回归 + MLP
- [ ] `week2_deap_features.ipynb` + `deap_windows.npz`
- [ ] `week3_baseline.ipynb` + `week3_results.md`
- [ ] `week4_eegnet.ipynb`
- [ ] `report.pdf`：两页复现记录 + 三个还没想明白的问题

## 链接

- SEED 数据集：https://bcmi.sjtu.edu.cn/home/seed/
- d2l：https://zh.d2l.ai
- MNE 教程：https://mne.tools/stable/auto_tutorials/index.html
- DEAP：https://www.eegdeap.com
- braindecode：https://braindecode.org
