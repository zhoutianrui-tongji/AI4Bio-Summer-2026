# AI4Bio Summer 2026

2026 年 8 月，我参加了为期四周的 AI4Bio 暑期培训。这份记录围绕一个我在作业和挑战赛里反复遇到的问题展开：换一批细胞、换一个评价指标，模型的优势还在吗？

[基因组挑战赛](challenge/) · [单细胞与虚拟细胞](week-02/Week2_Single_Cell_AI_Homework_SERVER_FINAL.ipynb) · [细胞通讯](week-03/analysis-261214.md) · [RNA 与小分子](week-04/Week4_RNA_homework.ipynb)

## 四周学习记录

| 周次 | 课程主题 | 作业与实践 |
| --- | --- | --- |
| 01 | 基因组基础模型 | Enformer 作业题涉及染色质信号预测、碱基贡献度和 rs12740374 变异效应。[课程与题目笔记](course-261214.md) |
| 02 | 单细胞基础模型与虚拟细胞 | 实现 Geneformer 排序编码、流式数据加载和分组查询注意力，在 H1 细胞上比较两种扰动预测方法。[Notebook](week-02/Week2_Single_Cell_AI_Homework_SERVER_FINAL.ipynb) |
| 03 | 经典与非经典细胞通讯 | 用 NCEM 从模拟空间数据中恢复有方向的细胞通讯关系，讨论怎样把代谢物信号纳入空间图模型。[分析](week-03/analysis-261214.md) · [Notebook](week-03/Week3_Q4_NCEM_v5_response_effect.ipynb) |
| 04 | RNA 结构、互作与设计 | 用 GerNA-Bind 对 MALAT1 结构 4PLX 和 5 种候选小分子进行亲和力与结合位点预测。[Notebook](week-04/Week4_RNA_homework.ipynb) · [结果表](week-04/results/) |

## 基因组挑战赛 · 换一种细胞后，预测还能改进吗？

比赛要求根据 DNA 序列预测新细胞类型中的染色质信号。我在已有预测的基础上，尝试用 CTCF 序列基序和 Caduceus 模型提供的信息，筛掉一小部分原先判为阳性的位置。

在 3 种验证细胞上，CTCF 的 Matthews 相关系数（MCC）平均提高 **0.00441**。把每种细胞再按基因组位置分成 5 组后，15 组的改进都为正。这个提升很小，值得记录的是它在不同分组里的表现，以及早一轮方案为什么没通过筛选。[查看验证结果和最终方案](challenge/)

## 三次作业里，我怎样判断模型表现

### 02 · 预测整体变化和找出具体基因，结论会变

我按扰动基因把 H1 数据分成 80% 训练集和 20% 测试集。比较表达变化的相关性时，PerturbMean 领先。改看差异表达基因的重合程度时，Linear 略好，但两种方法找到的重合基因都很少。

| 指标 | [Linear](week-02/results/linear.csv) | [PerturbMean](week-02/results/perturb_mean.csv) |
| --- | ---: | ---: |
| Pearson Delta | 0.2614 | **0.3655** |
| DE Overlap@200 | **0.000667** | 0.000333 |

[Notebook 的 Q2.2 和 Q2.3](week-02/Week2_Single_Cell_AI_Homework_SERVER_FINAL.ipynb) 记录了两项指标的计算及解释。表头链接提供 DE 评估的汇总统计。

### 03 · NCEM 能找回多少条已知通讯关系？

模拟数据里有 100 种有方向的细胞类型组合，其中 10 条预设了通讯关系。我按 NCEM 对接收细胞状态的效应大小排序，前 20 名找回了全部 10 条，也包含 10 条误报。全部组合的 AUROC 为 **0.9356**，AUPRC 为 **0.5200**。

![Top 20 NCEM couplings in simulated data](week-03/response-state.png)

星号标出了模拟时预设的关系。第一名是 CT1 → CT2，反向的 CT2 → CT1 也排得很靠前，却没有星号。这说明即使找回了全部预设关系，判断通讯方向仍有难度。[查看排名与分析](week-03/analysis-261214.md)

### 04 · 哪个小分子得分最高，哪个位点最值得关注？

在 5 种候选小分子中，MALAT1-IN-1 的[预测亲和力得分](week-04/results/affinity_results.csv)最高，为 **0.9379**。对这个分子，模型给 RNA 序列第 6 位的 G 打出了最高的[位点得分](week-04/results/best_binding_residue.csv) **0.2887**。两项分数衡量不同问题，均为模型预测，实验结合强度仍需测量。

## 阅读与运行

这是个人学习档案。每份 Notebook 以所在目录为工作目录。第 2 周需要 H1 数据和 Geneformer V1 词典，第 3 周需要课程模拟数据，第 4 周需要 GerNA-Bind 环境与模型文件。挑战赛后期实验依赖前期预测和缓存。仓库保留分析代码、图和汇总表，原始数据、课程文件、模型权重和参赛提交文件留在本地。
