# 第 3 周

这周用 SVM 做情绪分类，重点是搞清楚评估协议。大概 12 小时。

## 要看

- [ ] Zheng, Zhu & Lu, 2019, IEEE TAC（SEED 稳定性那篇），重点看实验设置和结果：https://doi.org/10.1109/TAFFC.2017.2712143
- [ ] sklearn 文档：交叉验证：https://scikit-learn.org/stable/modules/cross_validation.html
- [ ] sklearn 文档：Pipeline：https://scikit-learn.org/stable/modules/compose.html

## 要做

- [ ] 被试内：每个被试单独 5 折，GroupKFold 按 trial 分，同一 trial 的窗不跨折
- [ ] StandardScaler + SVC(kernel='rbf')，valence 和 arousal 各跑一遍，记下每个被试的 accuracy 和 F1
- [ ] 跨被试：留一被试（LOSO），用 LinearSVC（样本多，RBF 会慢），记每个被试的 accuracy
- [ ] 汇总：两种协议 × 两个标签的 mean±std accuracy 和 F1
- [ ] 画混淆矩阵
- [ ] 写五行分析：被试内和跨被试差多少，哪类难

## 做完应该有

- [ ] `week3_baseline.ipynb`
- [ ] `week3_results.md`

## 顺便想一下

- [ ] 为什么一定要按 trial 分组
- [ ] 跨被试为什么难
- [ ] 为什么 StandardScaler 只在训练折上 fit
