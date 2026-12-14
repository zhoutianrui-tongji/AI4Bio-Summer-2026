# Genomics Challenge · 跨细胞类型预测

训练、验证、测试分别包含 8、3、3 种互不重叠的细胞类型。每条预测轨道对应一种细胞类型和一种信号的组合。10 种信号都在训练中出现过，难点在于把学到的规律用到新细胞上。

## 最终选择

我保留了 V10.1 对其他信号的预测，只调整 CTCF。对比两份预测文件，V15.3 将 2,061 个 CTCF 标签从 1 改成 0，其余标签保持不变。

| 验证细胞 | V10.1 MCC | V15.3 MCC | 变化 |
| --- | ---: | ---: | ---: |
| MM.1S | 0.39848 | 0.40341 | +0.00493 |
| PC-3 | 0.41940 | 0.42292 | +0.00352 |
| SK-N-SH | 0.45346 | 0.45824 | +0.00477 |

[逐细胞验证结果](results/v15_3_full_validation.csv) 是 CTCF 单项成绩。这里的比较使用课程验证集，不能据此推算隐藏测试集总分或名次。

## 实验是怎样推进的

1. [V14](genomics_challenge_v14_loco_threshold_refinement_3090.ipynb) 在每次留出一种细胞的条件下，检查 H3K27ac、H3K4me3 和 H3K36me3 的分类阈值。
2. [V15.1](genomics_challenge_v15_1_ctcf_cell_marginal_motif_caduceus_fusion_3090.ipynb) 将 CTCF 基序特征与 Caduceus 预测结合，考察基序能提供多少额外信息。
3. [V15.2](genomics_challenge_v15_2_ctcf_champion_matched_selective_residual_audit_3090.ipynb) 把修正应用到 V10.1。交叉验证中只有 2/3 的结果改善，最差一组 MCC 下降 0.00326，[这一轮没有通过筛选](results/v15_2_decision.csv)。
4. [V15.3](genomics_challenge_v15_3_ctcf_double_holdout_confirmatory_audit_3090.ipynb) 固定权重 0.30，只允许移除阳性，最多改动 0.1% 的位置。将每条染色体上的窗口按位置分成五段，再与三种验证细胞交叉分组。[15 组](results/v15_3_double_holdout_units.csv)的 MCC 平均提高 0.00422，最小提高 0.00031。[汇总表](results/v15_3_double_holdout_summary.csv) 反映同一验证集内的稳定性。参数选择也用过这批数据，15 组不能当作 15 次独立外部验证。
5. [V16](genomics_challenge_v16_rest_max_lowrisk_opportunity_screen_3090.ipynb) 检查 REST 和 MAX。REST 的提升在重采样时不稳定，MAX 选出的权重为零，[两项都保留原预测](results/v16_rest_max_decision.csv)。

## 文件核验

[格式检查 Notebook](最终提交预测文件生成与审计.ipynb) 对照官方模板核验行序和标签格式。最终文件覆盖 2,013 个窗口和 16 条轨道，共 32,208 行，每行包含 1,024 个二元标签。核验通过，文件与 V15.3 预测逐字节一致。
