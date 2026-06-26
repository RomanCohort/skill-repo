# CENSOR-MER: 仿生双通道微表情识别系统

> **项目路径**: `D:/censor`

## 触发条件
用户提到: CENSOR, MER, 微表情, 表情识别, 双通路, fusiform-amygdala

## 项目概述

CENSOR是一个仿生双通道微表情识别系统，模拟人类视觉系统的梭状回-杏仁核回路：

### 核心架构（7阶段）
```
输入视频 (B×3×16×224×224)
  │
  ├── [Stage 1] 仿生预处理
  │   ├── SaliencyDetector (中央凹采样)
  │   ├── rPPGExtractor (远程光电容积描记)
  │   └── TVL1OpticalFlow (TV-L1光流)
  │
  ├── [Stage 2] 双通路骨干
  │   ├── FastPath: 3D ResNet-18 (光流) → 512-D
  │   └── SlowPath: 3D Swin-Transformer (RGB+rPPG) → 768-D
  │
  ├── [Stage 3] 梭状回-杏仁核注意电路
  ├── [Stage 4] 时空融合 TSFmicroFusion
  ├── [Stage 5] 动态AU解码器 (BiLSTM, 28 AUs)
  ├── [Stage 6] MoE头 (3专家 + PersonalizedRadar TTA)
  └── [Stage 7] 情绪报告生成器
```

### 关键指标
| 指标 | 数值 |
|------|------|
| 总参数量 | 68,353,230 |
| CASME II准确率 | 91.35% |
| SAMM准确率 | 84.77% |

## 工作流程

### Step 1: 确认任务

询问用户要执行的操作：
1. **训练模型** - 在CASME II/SAMM/SMIC上训练
2. **推理预测** - 对视频进行微表情识别
3. **评估性能** - 运行基准测试
4. **生成报告** - 生成情绪分析报告
5. **查看架构** - 探索模型代码

### Step 2: 执行

#### 训练模型
```bash
cd D:/censor

# 确认数据集位置
# 默认: --synthetic_data 用于调试
# 真实数据: --data_root ./data/CASME_II

python train.py --epochs 50 --batch_size 16 --lr 1e-4
```

#### 推理预测
```python
# 需要用户提供视频路径
# 运行 main.py 进行前向传播
# 输出: ME类别、AU强度、Apex帧、情绪报告
```

### Step 3: 关键参数确认

| 参数 | 默认值 | 说明 |
|------|--------|------|
| au_loss_weight (α) | 0.5 | AU损失权重 |
| moe_loss_weight (β) | 0.01 | MoE负载均衡权重 |
| landmark_weight (γ) | 0.1 | OPD地标损失权重 |

## 生物启发增强

### 1. 动态拓扑网络 (DTN)
- 细胞骨架力学敏感通道启发
- 特征边由张力调制

### 2. 元可塑性记忆
- KV Cache (短期) + 甲基化 (长期)
- 情绪强度触发LoRA权重巩固

### 3. 生物MoE (BioMoE)
- 门控依赖输入 + 历史反馈
- 膜电位 + 情绪增益 + 心境

## 数据集

| 数据集 | 样本 | 被试 | 帧率 | 类别 |
|--------|------|------|------|------|
| CASME II | 247 | 26 | 200fps | 5-7 |
| SAMM | 159 | 32 | 200fps | 7-8 |
| SMIC-HS | 164 | 16 | 100fps | 3 |
| MMEW | 300 | 36 | 90fps | 7 |

## 注意事项

1. **投稿状态**: IMAVIS拒稿，已重构投递PRL，后转投JVCIR
2. **数据集许可**: 大多数数据集需要签署许可协议
3. **GPU内存**: 默认batch_size=2以适应显存限制

## 相关记忆

- [[project_censor_prl_submission]] - PRL投稿
- [[project_censor_jvcir_submission]] - JVCIR投稿

## 引用

```bibtex
@article{censor2025,
  title={Censor: A Biomimetic Dual-Pathway Micro-Expression Recognition System},
  year={2025}
}
```
