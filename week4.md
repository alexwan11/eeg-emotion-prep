# 第 4 周

这周换成 EEGNet，再读一篇论文，最后写两页复现记录。大概 14 小时。

## 要看

- [ ] EEGNet 论文 Lawhern et al., 2018, J. Neural Eng.，重点看网络结构和实验：https://doi.org/10.1088/1741-2552/aace8c
- [ ] EEG2Video（Liu et al., 2024, NeurIPS），读摘要、引言、Fig.1 和 Limitations：https://openreview.net/forum?id=RfsfRn9OFd
- [ ] braindecode 文档的 EEGNet 例子：https://braindecode.org

## 要做

- [ ] 装 braindecode，把第 2 周的窗（32 通道 × 512 点，128 Hz）做成 Dataset
- [ ] 用 braindecode 的 EEGNet（EEGNetv4，旧版叫 EEGNet；n_chans=32、n_times=512、sfreq=128、n_outputs=2）
- [ ] 只跑 s01–s08 的 valence，折和第 3 周一样
- [ ] batch 32，Adam，lr 1e-3，30 epoch，记下每折 accuracy 和 F1
- [ ] 对比表：s01–s08 的 valence 上，SVM 和 EEGNet 的 accuracy / F1
- [ ] 画训练曲线和混淆矩阵
- [ ] 写两页复现记录：数据、方法、结果、踩的坑，结尾写三个还没想明白的问题
- [ ] 整理仓库：README 写怎么跑，补上 requirements 和 report.pdf

## 做完应该有

- [ ] `week4_eegnet.ipynb`
- [ ] `report.pdf`

## 顺便想一下

- [ ] EEGNet 里 temporal conv、depthwise spatial conv、separable conv 各在干嘛
- [ ] EEG2Video 在解决什么，和你的情绪分类差在哪
- [ ] 用三句话向别人说清你做了什么，你会怎么说
