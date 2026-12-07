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

## 助教反馈后的修改（最新）

助教在 proposal 的 Data 评论里建议考虑**同一品牌其他门店的历史记录**。这一版加了 5 个 `chain_` 特征（共 28 个特征），
所有数字因此有小幅变化。改动前的版本是 commit `fa3ae3b`。

| 项目 | 内容 |
|---|---|
| 品牌 | 清洗后的店名（大写，去掉标点、店号、公司后缀）。`DUNKIN DONUTS`、`DUNKIN'` 等写法会归到 `DUNKIN`；只由通用词组成的店名（`CAFE`、`PIZZA`）不算品牌 |
| 其他门店 | 同一品牌、**不同地址**的执照。同一地址的不算（同一家店换执照，或同一集市里的摊位） |
| 使用的历史 | 其他门店在**本次检查时间之前**的常规检查（2019 年 7 月 FDA 规则之后），不使用同一时刻或之后的任何记录 |
| 新特征 | `chain_n_other_branches`、`chain_n_prior_routine`、`chain_serious_rate`、`chain_priority_per_insp`、`chain_serious_rate_365d` |
| 构造位置 | `data_cleaning_and_modeling.ipynb` 第 1.6 节（含 300 条抽样的直接重算核对） |

**加了之后的效果**（notebook 里的 "What the chain features add" 一节，输出在 `outputs/test_metrics_chain_ablation.csv`）：

| 模型 | 指标 | 不含 chain 特征 | 含 chain 特征 | 差值（95% 置信区间） |
|---|---|---|---|---|
| LightGBM | ROC-AUC | 0.707 | 0.710 | +0.003（0.001 到 0.005） |
| LightGBM | Precision@100/月 | 43.3% | 43.5% | +0.2 个点（−0.5 到 0.8） |
| 逻辑回归 | ROC-AUC | 0.705 | 0.708 | +0.003（0.002 到 0.004） |
| 逻辑回归 | Precision@100/月 | 43.0% | 43.6% | +0.5 个点（0.2 到 0.8） |

- 不含 chain 特征的结果与上一版完全一致，所以差值只来自新特征。
- **整体提升很小**：ROC-AUC 提高 0.003，区间不含 0；每月挑 100 家时 LightGBM 的命中率基本不变。
- **提升集中在有其他门店的店**：test 期有 3,401 次检查（26%）属于这类，LightGBM 的 ROC-AUC 从 0.686 升到 0.697
  （+0.011，0.004 到 0.017）；其余 9,701 次没有变化。
- **新开门店样本太少**：test 期只有 135 次检查是"新执照的第一次检查且品牌有其他门店"，ROC-AUC 从 0.586 到 0.613，
  区间（−0.054 到 0.107）包含 0，下不了结论。
- **为什么提升小**：连锁店的检查里 96% 已经有自己的检查历史，主要信息已经在原有特征里；连锁店本身风险也偏低
  （严重违规率 16.8%，其余为 23.2%），很少排进每月前 100。

## 第二版相对第一版的变化

第一版用的是旧的 `model_table.csv`（44,928 行）。第二版换成修正后的表（43,895 行），所以所有数字都变了：

| 修正 | 内容 |
|---|---|
| 街区 | 改用邮编划分（21 个街区），不再用自由文本的 `city` 字段（原来 49% 的检查都落在 "DOWNTOWN/CENTRAL"） |
| 常规检查 | 不合格后 30–90 天内的晚复查不再算常规检查（test 期少了 437 行，这些行的实际严重违规率只有 9.2%） |
| 特征 | 新增 4 个 `_fda` 特征：只统计 2019 年 7 月 FDA Food Code 切换之后的历史 |
| notebook | 新增置信区间、分年度结果、重训练检验；修了 `outputs/figures/` 目录不存在时报错的问题；带输出保存 |

## 文件

| 文件 | 说明 |
|---|---|
| `predictive_modeling.ipynb` | 交付 notebook（从 `model_table.csv` 开始，可直接跑，约 40 秒） |
| `data/processed/model_table.csv` | 输入：数据清理任务产出的干净表（43,895 行，已切 train/valid/test） |
| `outputs/test_predictions.csv` | **★ 交付概率表**（13,102 行 = test 期实际做过的常规检查） |
| `outputs/test_metrics.csv` | 四项指标（ROC-AUC / PR-AUC / Brier / Precision@K） |
| `outputs/test_metrics_ci.csv` | 各指标的 95% 置信区间 |
| `outputs/test_metrics_by_year.csv` | 2025 和 2026 分年度指标 |
| `outputs/test_metrics_refit_2026.csv` | 重训练检验：加入 2025 年数据后在 2026 年的表现 |
| `outputs/test_metrics_chain_ablation.csv` | 含与不含 chain 特征的对比 |
| `outputs/shap_top_features.csv` | SHAP 特征重要性排名（28 个特征） |
| `outputs/figures/evaluation.png` | ROC / 校准 / Precision@K 三图 |
| `outputs/figures/shap.png` | SHAP summary plot |

## 结果（test 2025–26，只在 test 评一次）

| 模型 | ROC-AUC | PR-AUC | Brier | Precision@100/月 |
|---|---|---|---|---|
| Historical-risk baseline | 0.685 (0.669–0.700) | 0.367 (0.347–0.388) | 0.161 | 0.406 (0.378–0.432) |
| Logistic regression | 0.708 (0.691–0.726) | 0.390 (0.367–0.413) | 0.154 | 0.436 (0.409–0.463) |
| LightGBM | 0.710 (0.692–0.729) | 0.393 (0.370–0.417) | 0.153 | 0.435 (0.405–0.464) |
| Random | 0.500 | 0.216 | — | 0.216 |

括号内是 95% 置信区间，按月整体重抽样（23 个测试月，1,000 次）得到。

**结论**

- **两个模型都明显好过历史风险 baseline**，差距的置信区间不含 0：LightGBM 的 ROC-AUC 高 0.025（0.012 到 0.038），
  逻辑回归高 0.023（0.011 到 0.036）。
- **LightGBM 和逻辑回归分不出高下**：ROC-AUC 只差 0.002（−0.002 到 0.006）。第一版里 LightGBM 领先 0.010，
  换成邮编街区并加入 `_fda` 特征后，逻辑回归追平了。排期仍用 `p_lightgbm`（排期优化基于它，且不比逻辑回归差），
  但报告里不能再写"LightGBM 最好"。
- **相对随机**：每月挑 100 家时，随机的命中率是 21.6%，模型提高到 43.5%。

## 分年度结果

| 模型 | ROC-AUC 2025 | ROC-AUC 2026 | Precision@100 2025 | Precision@100 2026 |
|---|---|---|---|---|
| Historical-risk baseline | 0.702 | 0.670 | 40.5% | 40.6% |
| Logistic regression | 0.732 | 0.683 | 45.5% | 41.5% |
| LightGBM | 0.739 | 0.679 | 46.2% | 40.5% |

- **所有模型在 2026 年都变差了**，包括不需要训练的 baseline。模型相对 baseline 的优势在 2025 年有 5–6 个点，
  到 2026 年消失。
- **这不是模型过时造成的**：把 2025 年数据加进训练后，2026 年的结果基本没有变化（LightGBM 的 ROC-AUC 0.678 对 0.679）。
  2026 年本身更难预测，严重违规率也从 19.8% 升到 23.5%，原因目前不清楚。
- 报告里稳妥的说法：模型相对简单历史比率的增益平均存在，但逐年不稳定。

## SHAP 最重要的特征（test 样本 n=5000，mean |SHAP|）

| 排名 | 特征 | mean \|SHAP\| |
|---|---|---|
| 1 | days_since_last_serious | 0.176 |
| 2 | nbhd_serious_rate_365d | 0.148 |
| 3 | prior_serious_rate | 0.148 |
| 4 | prior_priority_per_insp | 0.113 |
| 5 | license_tenure_years | 0.113 |
| 6 | last_n_core | 0.110 |
| 7 | prior_priority_per_insp_fda | 0.098 |
| 8 | neighborhood | 0.093 |

**解释**

- 过去是否出过严重违规、违规的频率和严重程度，仍然是最强的信号。
- **值得写进报告的变化**：按邮编划分街区后，"街区近一年严重违规率"（`nbhd_serious_rate_365d`）从 19 个特征中的第 10 位
  （0.063）升到 28 个特征中的**第 2 位（0.148）**，`neighborhood` 本身也从 0.085 升到 0.093。原来的 `city` 字段把一半的检查
  归进同一个 "Downtown/Central"，掩盖了街区之间的差异。（几个排名来自不同的模型拟合，比较名次比比较具体数值更可靠。）
- `_fda` 特征有用但次要：`prior_priority_per_insp_fda` 排第 7（0.098），`prior_serious_rate_fda` 排第 15（0.030）。
- `chain_` 特征平均来看不重要：`chain_n_other_branches` 排第 13（0.037），三个 chain 比率排第 20–22（0.013–0.019）。
  这是对所有检查取平均，而四分之三的检查没有其他门店，这些特征对它们没有贡献。

完整 28 个特征见 `outputs/shap_top_features.csv`。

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
