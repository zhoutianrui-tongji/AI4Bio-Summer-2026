# Genomics Challenge · 跨细胞类型预测

训练、验证、测试分别包含 8、3、3 种互不重叠的细胞类型。每条预测轨道对应一种细胞类型和一种信号的组合。10 种信号都在训练中出现过，难点在于把学到的规律用到新细胞上。

## 最终选择

我保留了 V10.1 对其他信号的预测，只调整 CTCF。对比两份预测文件，V15.3 将 2,061 个 CTCF 标签从 1 改成 0，其余标签保持不变。

| 验证细胞 | V10.1 MCC | V15.3 MCC | 变化 |
| --- | ---: | ---: | ---: |
| MM.1S | 0.39848 | 0.40341 | +0.00493 |
| PC-3 | 0.41940 | 0.42292 | +0.00352 |
| SK-N-SH | 0.45346 | 0.45824 | +0.00477 |

[逐细胞结果](results/v15_3_full_validation.csv)只统计验证集上的 CTCF。下文的 MCC 变化都相对于各次实验所用的基线。

## 为什么换了对照模型

[V15.1](genomics_challenge_v15_1_ctcf_cell_marginal_motif_caduceus_fusion_3090.ipynb) 里，我用相同的随机种子训练了两套模型。CadOnly 用 Caduceus 表征和手工特征，Fusion 还从原始 DNA 序列里学习基序。我用两者的预测之差来修正 CTCF 分数。

[两次比较](results/v15_ctcf_decision.csv)给出了相反的结果。

| 比较方式 | 参照模型 | MCC 平均变化 |
| --- | --- | ---: |
| 在 8 种训练细胞中轮流留出一种，交叉选择修正权重和阈值 | CadOnly | +0.04105 |
| 把选出的权重 0.8 用到 3 种验证细胞上 | V10.1 | −0.03001 |

两次比较既换了细胞，也换了参照模型。要决定是否修改提交文件，我得直接和 V10.1 比。

## 从重新选参数到固定参数

[V15.2](genomics_challenge_v15_2_ctcf_champion_matched_selective_residual_audit_3090.ipynb) 每次用两种验证细胞选参数，在第三种细胞上评估。三次里有两次提升，另一次 MCC 下降了 0.00326。[这一轮保留了原预测](results/v15_2_decision.csv)。

用全部三种验证细胞一起选参数时，得到的方案是把权重降到 0.30，只将阳性改为阴性，改动上限为全部位置的 0.1%。[V15.3](genomics_challenge_v15_3_ctcf_double_holdout_confirmatory_audit_3090.ipynb) 固定了这组参数，检查改进是否集中在个别细胞或基因组区段。

我把每条染色体上的窗口按位置分成五段，再按段号和细胞类型分成 [15 组](results/v15_3_double_holdout_units.csv)。各组 MCC 都有提高，[平均提高 0.00422，最小提高 0.00031](results/v15_3_double_holdout_summary.csv)。选参数和分组检查用的是同一批验证数据，因此这 15 组反映的是验证集内部的差异。

## 其他信号沿用了哪些预测

[V14](genomics_challenge_v14_loco_threshold_refinement_3090.ipynb) 试过调整 H3K27ac、H3K4me3 和 H3K36me3 的分类阈值。轮流留出一种训练细胞时，[三项的平均 MCC 都下降了](results/v14_signal_decisions.csv)。

[V16](genomics_challenge_v16_rest_max_lowrisk_opportunity_screen_3090.ipynb) 里，REST 的提升在重采样时不稳定，MAX 选出的混合权重为零。[两项都沿用原预测](results/v16_rest_max_decision.csv)。

## 文件核验

[格式检查 Notebook](最终提交预测文件生成与审计.ipynb) 对照官方模板核验行序和标签格式。最终文件覆盖 2,013 个窗口和 16 条轨道，共 32,208 行，每行包含 1,024 个二元标签。核验通过，文件与 V15.3 预测逐字节一致。
