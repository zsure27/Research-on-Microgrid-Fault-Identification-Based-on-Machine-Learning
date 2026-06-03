## 论文实验与代码入口

| 论文实验内容 | 主要代码入口 | 主要输出目录 |
| --- | --- | --- |
| 纯净训练与纯净测试 | `run_pipeline()` 基础阶段 | `results/tables/baseline_performance/`, `results/figures/baseline_clean/` |
| 加噪增强训练与鲁棒性测试 | `generate_noisy_dataset()`, `add_gaussian_noise()` | `results/tables/baseline_performance/`, `results/figures/noise_robustness/` |
| 多噪声强度鲁棒性扫描 | `run_noise_sweep_experiment()` | `results/tables/noise_robustness/`, `results/figures/comparative_analysis/` |
| 固定权重与自适应融合 | `compute_fixed_blending()`, `compute_performance_adaptive_blending()`, `compute_confidence_adaptive_blending()`, `compute_hybrid_adaptive_blending()` | `results/tables/ensemble_fusion/` |
| 模块与特征工程消融 | `run_module_ablation_experiment()`, `run_feature_engineering_ablation()` | `results/tables/ablation_studies/` |
| 重复分组稳定性实验 | `run_repeated_group_experiment()` | `results/tables/noise_robustness/` |
| 分层故障诊断 | `run_hierarchical_fault_diagnosis_experiment()` | `results/tables/hierarchical_diagnosis/` |
| XGBoost SHAP 解释性分析 | `generate_xgboost_shap_plots()` | `results/figures/interpretability_shap/` |

## 复现约束

- 数据切分使用 `GroupShuffleSplit` 和 `Group_ID`，降低同一时间断面泄漏风险。
- 标准化、物理增强特征统计量和 SMOTE 只在训练集拟合。
- 固定随机种子见 `src/microgrid_fault_diagnosis/config.py`。
- 输出目录由 `src/microgrid_fault_diagnosis/artifacts.py` 统一管理，便于审查者按实验类型核对图表。
