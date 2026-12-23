# BCMI-prep · 四周寒假准备计划

目标：4 周后拿到一件能发给 BCMI（郑伟龙组）看的东西——**一个可运行的 GitHub 仓库 + 一份 2 页复现笔记**。

## 每周计划

- [ ] [第 1 周：深度学习基础 + 第一次接触脑电](week1.md)
- [ ] [第 2 周：EEG 特征工程：从 DEAP 到 DE 特征](week2.md)
- [ ] [第 3 周：情绪识别 baseline + 正确的评估](week3.md)
- [ ] [第 4 周：EEGNet + 读组里论文 + 写复现笔记](week4.md)

## 统一设定

- **数据**：只用 **DEAP**（情绪 EEG）。第 1 周 Day 1 去 https://www.eegdeap.com 填表申请。
- **环境**：`conda create -n bcmi python=3.11 -y && conda activate bcmi`，然后 `pip install -r requirements.txt`。
- **仓库**：所有 notebook、`log.md`、`report.pdf` 都放在这个仓库里。
- **节奏**：每周约 12–15 小时；不选做，按每个文件里的顺序全做。

## 4 周后的产物

- [ ] `week1_d2l.ipynb`：线性回归 + MLP（Fashion-MNIST）
- [ ] `week1_mne_intro.ipynb`：MNE 教程跑通
- [ ] `week2_deap_features.ipynb` + `deap_windows.npz`：DEAP 的 DE 特征
- [ ] `week3_baseline.ipynb` + `week3_results.md`：SVM baseline（被试内 + 跨被试）
- [ ] `week4_eegnet.ipynb`：EEGNet 对比（s01–s08）
- [ ] `report.pdf`：2 页复现笔记 + 3 个想问郑老师的问题
- [ ] `log.md`：每天的学习记录

## 执行规则

1. 看一个视频 / 一段文档，就敲一段代码；只收藏不敲等于没学。
2. 每个 notebook 顶部写“今天要回答的问题”，结尾写 3 行小结。
3. 每天在 `log.md` 记几行：目标 / 做了什么 / 卡在哪 / 下一步。
4. 卡住超过 1 小时：先查官方文档或 GitHub issue，再把问题和解法写进笔记。

## 常用链接

- 郑伟龙个人主页：https://weilongzheng.github.io/
- BCMI 实验室：https://bcmi.sjtu.edu.cn/
- SEED 数据集：https://bcmi.sjtu.edu.cn/home/seed/
- 《动手学深度学习》：https://zh.d2l.ai
- MNE 教程：https://mne.tools/stable/auto_tutorials/index.html
- DEAP：https://www.eegdeap.com
- braindecode：https://braindecode.org
- scikit-learn 交叉验证：https://scikit-learn.org/stable/modules/cross_validation.html
