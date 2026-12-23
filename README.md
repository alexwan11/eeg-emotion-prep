# bcmi-prep

寒假 4 周，为进 BCMI（郑伟龙组）做准备。目标很简单：开学前能把 DEAP 的情绪识别从数据走到 EEGNet，有一条拿得出手的结果，也能说清楚自己到底做了什么。

每周一个文件，做完一项就把 `[ ]` 改成 `[x]`。

- [ ] [第 1 周](week1.md)：PyTorch 基础，顺便把 MNE 跑一遍
- [ ] [第 2 周](week2.md)：读 SEED / DEAP 论文，把 DEAP 做成 DE 特征
- [ ] [第 3 周](week3.md)：SVM 做情绪分类，被试内和跨被试都测
- [ ] [第 4 周](week4.md)：跑 EEGNet，读 EEG2Video，写复现笔记

## 怎么用

数据只用 DEAP，第一周第一天先去 https://www.eegdeap.com 填表申请。

环境：

```bash
conda create -n bcmi python=3.11 -y
conda activate bcmi
pip install -r requirements.txt
```

每天学完在 `log.md` 里记几行。卡住超过一小时就先查官方文档，再把问题和解法写下来。

## 最后要有的东西

- [ ] `week1_d2l.ipynb`、`week1_mne_intro.ipynb`
- [ ] `week2_deap_features.ipynb` + `deap_windows.npz`
- [ ] `week3_baseline.ipynb` + `week3_results.md`
- [ ] `week4_eegnet.ipynb`
- [ ] `report.pdf`：两页复现笔记，最后写三个想问郑老师的问题

## 链接

- 郑伟龙：https://weilongzheng.github.io/
- BCMI：https://bcmi.sjtu.edu.cn/
- SEED：https://bcmi.sjtu.edu.cn/home/seed/
- d2l：https://zh.d2l.ai
- MNE 教程：https://mne.tools/stable/auto_tutorials/index.html
- DEAP：https://www.eegdeap.com
- braindecode：https://braindecode.org
