# 预测建模（LR + LightGBM）交付说明

Group 22 · 波士顿食品安全检查项目。本文件说明**预测建模**这一项任务的交付内容。

| 任务 | 状态 |
|---|---|
| 数据清理与特征工程 | 已完成 |
| 预测建模（本文件） | 已完成 |
| 排期优化 | 已完成（`inspection_scheduling.ipynb`） |
| 报告与展示 | 待完成 |

从数据清理任务产出的 `model_table.csv` 出发，训练三个模型（历史风险 baseline、逻辑回归、LightGBM），
评估四项指标，并导出 **test 期每次检查的预测概率表**，作为排期优化的输入。

> 同样的模型也在 `data_cleaning_and_modeling.ipynb` 的第 2 节里，两个 notebook 写出的 `test_predictions.csv` 相同
> （只在浮点数最后一位有舍入差异）。

## 这一版相对第一版的变化

第一版用的是旧的 `model_table.csv`（44,928 行）。这一版换成修正后的表（43,895 行），所以所有数字都变了：

| 修正 | 内容 |
|---|---|
| 街区 | 改用邮编划分（21 个街区），不再用自由文本的 `city` 字段（原来 49% 的检查都落在 "DOWNTOWN/CENTRAL"） |
| 常规检查 | 不合格后 30–90 天内的晚复查不再算常规检查（test 期少了 437 行，这些行的实际严重违规率只有 9.2%） |
| 特征 | 新增 4 个 `_fda` 特征：只统计 2019 年 7 月 FDA Food Code 切换之后的历史 |
| notebook | 新增置信区间、分年度结果、重训练检验；修了 `outputs/figures/` 目录不存在时报错的问题；带输出保存 |

## 文件

| 文件 | 说明 |
|---|---|
| `predictive_modeling.ipynb` | 交付 notebook（从 `model_table.csv` 开始，可直接跑，约 20 秒） |
| `data/processed/model_table.csv` | 输入：数据清理任务产出的干净表（43,895 行，已切 train/valid/test） |
| `outputs/test_predictions.csv` | **★ 交付概率表**（13,102 行 = test 期实际做过的常规检查） |
| `outputs/test_metrics.csv` | 四项指标（ROC-AUC / PR-AUC / Brier / Precision@K） |
| `outputs/test_metrics_ci.csv` | 各指标的 95% 置信区间 |
| `outputs/test_metrics_by_year.csv` | 2025 和 2026 分年度指标 |
| `outputs/test_metrics_refit_2026.csv` | 重训练检验：加入 2025 年数据后在 2026 年的表现 |
| `outputs/shap_top_features.csv` | SHAP 特征重要性排名（23 个特征） |
| `outputs/figures/evaluation.png` | ROC / 校准 / Precision@K 三图 |
| `outputs/figures/shap.png` | SHAP summary plot |

## 结果（test 2025–26，只在 test 评一次）

| 模型 | ROC-AUC | PR-AUC | Brier | Precision@100/月 |
|---|---|---|---|---|
| Historical-risk baseline | 0.685 (0.669–0.700) | 0.367 (0.347–0.388) | 0.161 | 0.406 (0.378–0.432) |
| Logistic regression | 0.705 (0.688–0.722) | 0.388 (0.366–0.411) | 0.154 | 0.430 (0.403–0.457) |
| LightGBM | 0.707 (0.689–0.726) | 0.391 (0.368–0.415) | 0.153 | 0.433 (0.403–0.461) |
| Random | 0.500 | 0.216 | — | 0.216 |

括号内是 95% 置信区间，按月整体重抽样（23 个测试月，1,000 次）得到。

**结论**

- **两个模型都明显好过历史风险 baseline**，差距的置信区间不含 0：LightGBM 的 ROC-AUC 高 0.022（0.008 到 0.035），
  逻辑回归高 0.020（0.008 到 0.033）。
- **LightGBM 和逻辑回归分不出高下**：ROC-AUC 只差 0.002（−0.001 到 0.005）。第一版里 LightGBM 领先 0.010，
  换成邮编街区并加入 `_fda` 特征后，逻辑回归追平了。排期仍用 `p_lightgbm`（排期优化基于它，且不比逻辑回归差），
  但报告里不能再写"LightGBM 最好"。
- **相对随机**：每月挑 100 家时，随机的命中率是 21.6%，模型提高到 43%。

## 分年度结果

| 模型 | ROC-AUC 2025 | ROC-AUC 2026 | Precision@100 2025 | Precision@100 2026 |
|---|---|---|---|---|
| Historical-risk baseline | 0.702 | 0.670 | 40.5% | 40.6% |
| Logistic regression | 0.729 | 0.679 | 44.8% | 41.2% |
| LightGBM | 0.735 | 0.677 | 45.9% | 40.5% |

- **所有模型在 2026 年都变差了**，包括不需要训练的 baseline。模型相对 baseline 的优势在 2025 年有 4–5 个点，
  到 2026 年消失。
- **这不是模型过时造成的**：把 2025 年数据加进训练后，2026 年的结果没有变化（LightGBM 的 ROC-AUC 0.676 对 0.677）。
  2026 年本身更难预测，严重违规率也从 19.8% 升到 23.5%，原因目前不清楚。
- 报告里稳妥的说法：模型相对简单历史比率的增益平均存在，但逐年不稳定。

## SHAP 最重要的特征（test 样本 n=5000，mean |SHAP|）

| 排名 | 特征 | mean \|SHAP\| |
|---|---|---|
| 1 | days_since_last_serious | 0.172 |
| 2 | prior_serious_rate | 0.148 |
| 3 | nbhd_serious_rate_365d | 0.148 |
| 4 | prior_priority_per_insp | 0.129 |
| 5 | license_tenure_years | 0.117 |
| 6 | last_n_core | 0.112 |
| 7 | neighborhood | 0.100 |
| 8 | followups_after_last_routine | 0.098 |

**解释**

- 过去是否出过严重违规、违规的频率和严重程度，仍然是最强的信号。
- **值得写进报告的变化**：按邮编划分街区后，"街区近一年严重违规率"（`nbhd_serious_rate_365d`）从 19 个特征中的第 10 位
  （0.063）升到 23 个特征中的**第 3 位（0.148）**，`neighborhood` 本身也从 0.085 升到 0.100。原来的 `city` 字段把一半的检查
  归进同一个 "Downtown/Central"，掩盖了街区之间的差异。（两个排名来自两次不同的模型拟合，比较名次比比较具体数值更可靠。）
- `_fda` 特征有用但次要：`prior_priority_per_insp_fda` 排第 10（0.085），`prior_serious_rate_fda` 排第 12（0.057）。

完整 23 个特征见 `outputs/shap_top_features.csv`。

## 怎么跑

- 依赖见项目根目录的 `requirements.txt`（`numpy pandas scikit-learn lightgbm shap matplotlib scipy`）。
- 在项目根目录打开 notebook 运行即可（`data/` 和 `outputs/` 与 notebook 同级）。
- 如果要从原始数据重新生成 `model_table.csv`，先跑 `data_cleaning_and_modeling.ipynb`。

## 交付概率表字段说明

一行 = test 期（2025-01 至 2026-11）Boston **实际做过的一次常规检查**（同一家店可出现多次）。

| 字段 | 含义 |
|---|---|
| `inspection_id`, `licenseno`, `businessname`, `date` | 检查/店家标识 |
| `licensecat`, `neighborhood` | 执照类型、街区（按邮编划分，共 21 个） |
| `days_since_last_routine` | 距上次常规检查天数（overdue-first 策略用） |
| `p_baseline` | 历史风险概率（historical-risk-first 策略用） |
| `p_lightgbm` | **预测概率（prediction-informed 策略用，主模型）** |
| `p_logistic` | 逻辑回归概率（备用/对比） |
| `actual_serious` | 真实结果（算策略真实检出率用） |
