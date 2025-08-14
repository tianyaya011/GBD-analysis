# Models

该目录包含为中风预测而开发的机器学习模型及其评估指标。

## 模型文件
- `logistic_regression_model.pkl`: 逻辑回归模型（准确率 78.8%）
- `decision_tree_model.pkl`: 决策树模型（准确率98.0%）
- `random_forest_model.pkl`: 随机森林模型（准确率 98.9%）
- `ensemble_model.pkl`: 结合三种方法的 Stacking 集成模型（准确率达 99.9%）

## 超参数
- 逻辑回归：C=0.01，惩罚='l1'，求解器='liblinear' 
- 决策树：criterion='gini'，max_depth=50，min_samples_leaf=1，min_samples_split=5
-  随机森林：n_estimators=100，max_depth=20，min_samples_split=2，class_weight='balanced_subsample'

## 评估指标
- `model_performance_comparison.csv`:所有模型的精度、召回率、F1 分数和 AUC 表
- `confusion_matrices.json`:测试数据上每个模型的混淆矩阵
- `feature_importance.csv`: 随机森林模型的特征重要性排名

## 模型开发过程
该模型的开发采用了以下技术：

- 用于处理类别不平衡的 SMOTE 
- 用于特征归一化的 StandardScaler 
- 5 倍交叉验证 
- 网格搜索超参数优化