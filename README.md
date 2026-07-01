# scGPT 单细胞转录组 Fine-tuning

## 项目概述

本项目基于 [scGPT](https://github.com/bowang-lab/scGPT) 框架，对 **Norman 数据集** 进行 fine-tuning，实现批次效应去除（Batch Integration）任务。scGPT 是一个基于生成式预训练 Transformer 的单细胞RNA-seq分析基础模型。

## 数据集

- **数据集**: Norman CRISPR Perturbation 数据集
- **来源**: OSS `oss://dataset-transfer.oss-cn-wulanchabu.aliyuncs.com/scgpt-optimization-1782792034/norman_scgpt_ready.h5ad`
- **本地路径**: `./data/norman_scgpt_ready.h5ad`
- **样本数量**: 27,658 个细胞
- **基因数量**: 1,974 个基因（HVG筛选后保留1,200个）
- **批次数量**: 8 个批次
- **细胞类型**: 7 类（Ctrl, Erythroid, Granulocyte/apoptosis, Pioneer factors, Pro-growth, Megakaryocyte, G1 cell cycle arrest）

## 运行环境

- Python 3.13
- PyTorch 2.6.0 (CUDA 12.4)
- scGPT v0.2.5
- scanpy, anndata, scvi-tools

## 项目结构

```
scGPT/
├── data/                          # 数据目录
│   └── norman_scgpt_ready.h5ad    # Norman 数据集
├── save/                          # 模型保存目录
│   ├── best_model.pt              # 最佳 fine-tuned 模型
│   ├── dev_Norman-*/              # 训练过程目录
│   │   ├── best_model.pt
│   │   ├── model_e5.pt
│   │   ├── model_e10.pt
│   │   ├── model_e15.pt
│   │   ├── run.log
│   │   └── embeddings_*_umap*.png
│   └── embeddings_*_umap*.png     # UMAP 可视化结果
├── run_norman.py                  # 训练脚本
├── tutorials/                     # 官方教程
│   └── Tutorial_Integration.py    # 批次整合教程
├── scgpt/                         # scGPT 源码
├── README.md                      # 本文件
└── BASELINE.md                    # Baseline 结果
```

## 快速开始

### 1. 下载数据

数据已从 OSS 下载到 `./data/norman_scgpt_ready.h5ad`。

如需重新下载：
```bash
python3 -c "
import oss2
auth = oss2.Auth('YOUR_ACCESS_KEY_ID', 'YOUR_ACCESS_KEY_SECRET')
bucket = oss2.Bucket(auth, 'https://oss-cn-wulanchabu.aliyuncs.com', 'dataset-transfer')
bucket.get_object_to_file('scgpt-optimization-1782792034/norman_scgpt_ready.h5ad', './data/norman_scgpt_ready.h5ad')
"
```

### 2. 运行训练

```bash
cd /inspire/cpfs/project/sais-ai-for-science-code/public/mession/test_example/scGPT
python3 run_norman.py
```

### 3. 使用预训练模型进行推理

训练后的模型保存在 `./save/best_model.pt`，可用于生成细胞嵌入或下游分析。

## 预训练模型

- **路径**: `/inspire/cpfs/project/sais-ai-for-science-code/public/mession/test_example/data/scgpt_integration/checkpoints/scGPT_human/`
- **配置**: 12层 Transformer, 8头注意力, 512维嵌入
- **词汇表**: 60,697 个基因

## 训练配置

| 参数 | 值 | 说明 |
|------|-----|------|
| epochs | 15 | 训练轮数 |
| batch_size | 64 | 批次大小 |
| lr | 1e-4 | 学习率 |
| mask_ratio | 0.4 | 掩码比例 |
| n_bins | 51 | 值分箱数 |
| n_hvg | 1200 | 高变基因数 |
| GEPC | True | 基因表达建模 |
| ecs_thres | 0.8 | 弹性细胞相似度 |
| dab_weight | 1.0 | DAR 目标权重 |
| DSBN | True | 领域特异批归一化 |

## 关键结果

| 指标 | 值 |
|------|-----|
| Validation MSE | 42.74 |
| Validation MRE | 1.05e6 |
| Validation DAB | 2.12 |
| avg_bio (scIB) | 0.3712 |
| NMI | 0.3543 |
| ARI | 0.2398 |
| ASW (cell-type) | 0.5194 |
| ASW (batch) | 0.9678 |
| PCR_batch | 0.4851 |
| Graph connectivity | 0.8761 |

## UMAP 可视化

训练过程中会生成 UMAP 可视化结果，按批次和细胞类型着色，保存在 `./save/` 目录下。