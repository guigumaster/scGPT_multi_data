# Baseline 结果

## 任务描述

在 Norman CRISPR Perturbation 数据集上对 scGPT 预训练模型进行 Fine-tuning，实现批次效应去除（Batch Integration）任务。

## 数据集信息

| 属性 | 值 |
|------|-----|
| 数据集 | Norman (CRISPR Perturbation) |
| 细胞数 | 27,658 |
| 基因数 | 1,974 (HVG: 1,200) |
| 批次 | 8 个 (batch 1-8) |
| 细胞类型 | 7 类 |
| 预训练模型 | scGPT_human (12层, 8头, 512维) |

## 训练参数

| 超参数 | 值 |
|--------|-----|
| 优化器 | Adam (lr=1e-4) |
| 学习率调度 | StepLR (gamma=0.9, step=1 epoch) |
| 训练轮数 | 15 |
| Batch size | 64 |
| 掩码比例 | 0.4 |
| 值分箱 | 51 bins |
| GEPC | True |
| ECS 阈值 | 0.8 |
| DAB 权重 | 1.0 |
| DSBN | True |
| 混合精度 (AMP) | True |
| 梯度裁剪 | max_norm=1.0 |

## 训练过程指标

| Epoch | Valid MSE | Valid MRE | Valid DAB | Best? |
|-------|-----------|-----------|-----------|-------|
| 1 | 104.47 | 3,762,560 | 5.28 | ✓ |
| 2 | 58.12 | 1,853,020 | 3.00 | ✓ |
| 3 | 47.02 | 1,060,477 | 2.91 | ✓ |
| 4 | 45.68 | 973,983 | 2.93 | ✓ |
| 5 | 45.31 | 1,051,660 | 2.78 | ✓ (avg_bio: 0.2865) |
| 6 | 45.50 | 1,091,596 | 2.62 | |
| 7 | 44.39 | 966,337 | 2.39 | ✓ |
| 8 | 44.00 | 1,038,448 | 2.44 | ✓ |
| 9 | 44.07 | 1,082,692 | 2.23 | |
| 10 | 43.13 | 1,069,646 | 2.28 | ✓ (avg_bio: 0.3232) |
| 11 | 43.40 | 1,098,376 | 2.18 | |
| 12 | 43.20 | 1,041,365 | 2.20 | |
| 13 | 42.90 | 1,063,144 | 2.14 | ✓ |
| 14 | 42.76 | 1,035,119 | 2.13 | ✓ |
| **15** | **42.74** | **1,054,063** | **2.12** | **✓ (avg_bio: 0.3712)** |

## 最终评估指标 (scIB)

| 类别 | 指标 | 值 |
|------|------|-----|
| **生物学保守性** | NMI | 0.3543 |
| | ARI | 0.2398 |
| | ASW (cell-type) | **0.5194** |
| **批次效应去除** | ASW (batch) | **0.9678** |
| | PCR_batch | 0.4851 |
| | Graph connectivity | 0.8761 |
| **综合** | avg_bio | **0.3712** |

## 分析

### 训练收敛性
- 模型在训练过程中稳定收敛，MSE 从 epoch 1 的 104.47 下降到 epoch 15 的 42.74
- DAB（批次判别损失）从 5.28 降低到 2.12，表明模型有效学习了批次不变表示
- 最佳验证损失出现在最后一个 epoch (15)，说明继续训练可能进一步改善

### 批次效应去除
- ASW (batch) 达到 0.9678，接近 1.0，表明不同批次的细胞在嵌入空间中高度混合
- Graph connectivity 为 0.8761，说明批次整合后细胞邻域结构保持良好
- PCR_batch 为 0.4851，表明批次方差被有效去除

### 生物学保守性
- ASW (cell-type) 为 0.5194，表明细胞类型分离较好
- NMI (0.3543) 和 ARI (0.2398) 显示聚类结构与真实标签有中等一致性
- avg_bio 综合评分为 0.3712

### 与官方教程对比
官方 PBMC 10K 教程中 avg_bio 通常在 0.4-0.5 范围。Norman 数据集结果略低 (0.3712)，可能是因为：
1. Norman 数据集包含扰动信息，细胞状态更复杂
2. 仅有 7 个细胞类型，某些类型之间相似度高
3. 数据集包含 8 个批次，批次效应更强

## 模型文件

| 文件 | 大小 | 说明 |
|------|------|------|
| `save/best_model.pt` | 207MB | 最佳 fine-tuned 模型 (epoch 15) |
| `save/dev_Norman-*/model_e5.pt` | 207MB | Epoch 5 检查点 |
| `save/dev_Norman-*/model_e10.pt` | 207MB | Epoch 10 检查点 |
| `save/dev_Norman-*/model_e15.pt` | 207MB | Epoch 15 检查点 |

## 可视化

UMAP 可视化结果保存在 `save/` 目录：
- `embeddings_batch_umap[cls]_e5.png` - Epoch 5 按批次着色
- `embeddings_batch_umap[cls]_e10.png` - Epoch 10 按批次着色
- `embeddings_batch_umap[cls]_e15.png` - Epoch 15 按批次着色
- `embeddings_celltype_umap[cls]_e5.png` - Epoch 5 按细胞类型着色
- `embeddings_celltype_umap[cls]_e10.png` - Epoch 10 按细胞类型着色
- `embeddings_celltype_umap[cls]_e15.png` - Epoch 15 按细胞类型着色