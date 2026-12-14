# AI4Bio Summer 2026

2026 年 8 月，我参加了为期四周的 AI4Bio 暑期培训。这里收录了[课程笔记](course-261214.md)、三份作业和[基因组挑战赛的实验记录](challenge/)。

| 周次 | 课程主题 | 作业与实践 |
| --- | --- | --- |
| 01 | 基因组基础模型 | Enformer 作业题涉及染色质信号预测、碱基贡献度和 rs12740374 变异效应。[课程与题目笔记](course-261214.md) |
| 02 | 单细胞基础模型与虚拟细胞 | 实现 Geneformer 排序编码、流式数据加载和分组查询注意力，在 H1 细胞上比较两种扰动预测方法。[Notebook](week-02/Week2_Single_Cell_AI_Homework_SERVER_FINAL.ipynb) |
| 03 | 经典与非经典细胞通讯 | 用 NCEM 从模拟空间数据中恢复有方向的细胞通讯关系，讨论怎样把代谢物信号纳入空间图模型。[分析](week-03/analysis-261214.md) · [Notebook](week-03/Week3_Q4_NCEM_v5_response_effect.ipynb) |
| 04 | RNA 结构、互作与设计 | 用 GerNA-Bind 对 MALAT1 结构 4PLX 和 5 种候选小分子进行亲和力与结合位点预测。[Notebook](week-04/Week4_RNA_homework.ipynb) · [结果表](week-04/results/) |

## 基因组挑战赛

我给使用 Caduceus 表征的模型加了一条分支，让模型从 DNA 序列里学习 CTCF 的结合基序。每次留出一种训练细胞做评估，加上这条分支后，八次的 Matthews 相关系数（MCC） 都有提高。但把同样的修正加到我准备用来提交的 V10.1 上，三个验证细胞的分数全降了。

后来我直接拿 V10.1 做对照，限制每次能改动的位置，只把一小部分阳性预测改成阴性。最终版只改了 2,061 个 CTCF 标签。在三种验证细胞上，CTCF 的 MCC平均提高了 0.00441。

[各版本的对照结果和取舍](challenge/)

## H1 细胞的扰动预测

我按扰动基因把 H1 数据分成 80% 训练集和 20% 测试集。比较表达变化的相关性时，PerturbMean 领先。改看差异表达基因的重合程度时，Linear 略好，但两种方法找到的重合基因都很少。

| 指标 | [Linear](week-02/results/linear.csv) | [PerturbMean](week-02/results/perturb_mean.csv) |
| --- | ---: | ---: |
| Pearson Delta | 0.2614 | **0.3655** |
| DE Overlap@200 | **0.000667** | 0.000333 |

[Notebook 的 Q2.2 和 Q2.3](week-02/Week2_Single_Cell_AI_Homework_SERVER_FINAL.ipynb) 记录了两项指标的计算及解释。表头链接提供 DE 评估的汇总统计。

## 用 NCEM 判断细胞通讯方向

模拟数据里有 100 种有方向的细胞类型组合，其中 10 条预设了通讯关系。我按 NCEM 对接收细胞状态的效应大小排序，前 20 名找回了全部 10 条，也包含 10 条误报。全部组合的 AUROC 为 **0.9356**，AUPRC 为 **0.5200**。

![Top 20 NCEM couplings in simulated data](week-03/response-state.png)

图中带星号的是预设的通讯方向。比如 CT1 → CT2 排在第 1，反过来的 CT2 → CT1 排在第 5。模型给两个方向都打了高分，模拟时只设定了前一个方向。[查看排名与分析](week-03/analysis-261214.md)

## MALAT1 与小分子的结合预测

GerNA-Bind 给 5 种小分子打分，MALAT1-IN-1 的[预测亲和力得分](week-04/results/affinity_results.csv)最高（0.9379）。再看它和 MALAT1 各个位点的[结合得分](week-04/results/best_binding_residue.csv)，排第一的是序列第 6 位的 G（0.2887）。实际结合强度还需要实验测量。

## 运行条件

从各份 Notebook 所在的目录启动 Jupyter。第 2 周需要 H1 数据和 Geneformer V1 词典，第 3 周需要课程模拟数据，第 4 周需要 GerNA-Bind 环境和权重。挑战赛后期实验还依赖早期版本的预测和缓存。原始数据、课件、权重和参赛提交文件保存在本地。
