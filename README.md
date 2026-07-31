# Ti-Fe-O 材料性能预测

本项目使用机器学习模型预测 Ti-Fe-O 材料的：

- Ultimate tensile strength（抗拉强度）
- Elongation（延伸率）

Notebook 同时比较 SVR、Random Forest、XGBoost 和人工神经网络（ANN），并进行交叉验证、固定训练集/测试集验证，以及基于模拟退火的配方逆向设计。

## 项目结构

```text
.
├── code/
│   └── ti_fe_o_model_training.ipynb
└── result/
    ├── ti_fe_o_augmented_training_dataset.xlsx
    └── ti_fe_o_augmented_test_dataset.xlsx
```

## 环境要求

- Python 3
- Jupyter Notebook 或 JupyterLab

安装依赖：

```bash
pip install numpy pandas scipy scikit-learn xgboost tensorflow openpyxl jupyter
```

## 使用方法

1. 打开 `code/ti_fe_o_model_training.ipynb`。
2. 确保两个 Excel 数据文件位于 Notebook 的当前工作目录中。

当前数据文件位于 `result/`，如果从 `code/` 目录运行 Notebook，请将 Notebook 第一段代码中的路径改为：

```python
TRAIN_FILE = Path("../result/ti_fe_o_augmented_training_dataset.xlsx")
TEST_FILE = Path("../result/ti_fe_o_augmented_test_dataset.xlsx")
```

3. 按顺序运行 Notebook 中的所有单元格。

程序会检查数据列、样本数量和 `source_id` 分组，随后训练模型并输出评估结果。

## 主要输出

- `model_evaluation_results.xlsx`：各模型在不同验证方法下的 R²、RMSE 和 MAE。
- `inverse_design_candidates.xlsx`：模拟退火得到的候选材料配方及预测性能。

输出文件会保存到 Notebook 的当前工作目录。

## 数据要求

训练集应包含 160 行、14 个 `source_id` 分组；测试集应包含 40 行、3 个 `source_id` 分组。数据需要包含模型使用的特征列、目标列和 `source_id` 列。

