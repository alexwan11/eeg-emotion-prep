# 第 3 周：情绪识别 baseline + 正确的评估

> 本周约 12 小时。完成后：有一张“被试内 vs 跨被试”的 baseline 结果表。

## 阅读

- [ ] Zheng, Zhu & Lu, 2019, IEEE Trans. Affective Computing：*Identifying Stable Patterns over Time for Emotion Recognition from EEG*（读全文）：https://weilongzheng.github.io/publication/zheng2017identifying/
- [ ] scikit-learn 文档：Cross-validation: evaluating estimator performance：https://scikit-learn.org/stable/modules/cross_validation.html
- [ ] scikit-learn 文档：Pipelines and composite estimators：https://scikit-learn.org/stable/modules/compose.html

## 实践

- [ ] 被试内协议：每个被试单独做 5 折，用 GroupKFold 按 trial 分组（同一 trial 的窗不跨折）
- [ ] 模型：StandardScaler + SVM(RBF)；valence、arousal 各跑一遍
- [ ] 记录每个被试的 accuracy、F1
- [ ] 跨被试协议：留一被试（LOSO），同样特征和分类器；记录每个被试 accuracy
- [ ] 汇总结果表：两种协议 × 两个标签的 mean ± std accuracy、F1
- [ ] 画混淆矩阵
- [ ] 写 5 行分析：被试内 vs 跨被试差多少？哪类更难？

## 交付

- [ ] `week3_baseline.ipynb`
- [ ] `week3_results.md`（结果表 + 5 行分析）

## 自测

- [ ] 为什么按 trial 分组切折？不分组会虚高多少？
- [ ] 跨被试为什么比被试内难？
- [ ] Pipeline 里 StandardScaler 为什么只能在训练折上 fit？
