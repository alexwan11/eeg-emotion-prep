# 第 3 周

这周用朴素的方法做情绪分类，重点是搞清楚怎么评估。大概 12 小时。

## 要看

- [ ] Zheng, Zhu & Lu, 2019, IEEE TAC（SEED 那篇稳定性文章），通读：https://weilongzheng.github.io/publication/zheng2017identifying/
- [ ] sklearn 文档：交叉验证：https://scikit-learn.org/stable/modules/cross_validation.html
- [ ] sklearn 文档：Pipeline：https://scikit-learn.org/stable/modules/compose.html

## 要做

- [ ] 被试内：每个被试单独 5 折，GroupKFold 按 trial 分，别让同一个 trial 的窗跨折
- [ ] StandardScaler + SVM(RBF)，valence 和 arousal 各跑一遍，记下每个被试的 accuracy 和 F1
- [ ] 跨被试：留一被试（LOSO），同样特征同样分类器，记每个被试的 accuracy
- [ ] 汇总：两种协议 × 两个标签的 mean±std accuracy 和 F1
- [ ] 画混淆矩阵
- [ ] 写五行分析：被试内和跨被试差多少，哪类难

## 做完应该有

- [ ] `week3_baseline.ipynb`
- [ ] `week3_results.md`

## 顺便想一下

- [ ] 为什么一定要按 trial 分组，不分组准确率会虚高多少
- [ ] 跨被试为什么难
- [ ] 为什么 StandardScaler 只能在训练折上 fit
