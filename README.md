# 基于机器学习的微电网故障识别实验代码

本项目用于复现论文《基于机器学习的微电网故障识别研究》中的实验流程，包括四分类故障诊断、噪声鲁棒性分析、SMOTE 与特征工程消融、固定/自适应融合策略对比、分层诊断和 XGBoost SHAP 特征归因分析。

## 目录结构

```text
基于机器学习的微电网故障识别研究/
├── main.py                              # 统一运行入口
├── pyproject.toml                       # 包元数据与依赖声明
├── requirements.txt                     # 兼容 pip 的依赖清单
├── data/
│   └── raw/raw_data.xlsx                # 原始微电网仿真数据
├── results/
│   ├── figures/
│   │   ├── baseline_clean/              # 纯净测试集性能图与混淆矩阵
│   │   ├── noise_robustness/            # 加噪测试集性能图与混淆矩阵
│   │   ├── comparative_analysis/        # 鲁棒性、消融、分层诊断等对比图
│   │   └── interpretability_shap/       # XGBoost SHAP 解释性图
│   └── tables/
│       ├── baseline_performance/        # 三类基础训练/测试场景结果
│       ├── noise_robustness/            # 噪声扫描与重复分组稳定性结果
│       ├── ablation_studies/            # 模块、SMOTE、特征工程消融结果
│       ├── ensemble_fusion/             # 固定权重与自适应融合结果
│       └── hierarchical_diagnosis/      # 两阶段分层诊断指标与混淆矩阵
└── src/microgrid_fault_diagnosis/
    ├── config.py                        # 随机种子、特征名、类别名、模型顺序
    ├── paths.py                         # 项目根目录与原始数据路径
    ├── artifacts.py                     # 审查用结果目录与表格路径函数
    ├── data.py                          # 数据加载、分组切分、增强接口
    ├── models.py                        # 模型训练、评估、融合接口
    ├── experiments.py                   # 鲁棒性、消融、分层诊断实验接口
    ├── visualization.py                 # 绘图接口
    └── pipeline.py                      # 完整论文实验流水线
```

## 运行方式

```bash
pip install -r requirements.txt
python main.py
```

也可以安装为本地包后运行：

```bash
pip install -e .
microgrid-fault-diagnosis
```

## 复现规范

实验使用 `Group_ID` 做分组切分，避免同一时间断面同时进入训练集和测试集；`StandardScaler`、物理增强特征统计量和 SMOTE 均只在训练集拟合；随机过程统一由 `RANDOM_STATE = 42` 控制。所有生成产物按论文实验类型分类保存到 `results/figures/` 和 `results/tables/`。
