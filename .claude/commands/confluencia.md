# Confluencia: circRNA药物发现多任务计算平台

> **项目路径**: `D:/confluencia-igem`

## 触发条件
用户提到: Confluencia, circRNA, 药物发现, 表位预测, PK/PD, RNACTM, MHC, 多任务

## 项目概述

Confluencia是一个面向circRNA药物发现的多任务计算平台，专为小样本(N<300)场景设计：

### 核心创新
| 创新点 | 说明 |
|--------|------|
| **样本量自适应MOE** | 根据数据量自动选择专家(Ridge/HGB/RF/MLP) |
| **RNACTM PK模型** | 首个circRNA六室药代动力学模型 |
| **Mamba3Lite编码器** | 三时间常数自适应状态空间递归 |
| **Bootstrap CI** | 小样本t分布，大样本bootstrap percentile |

### 核心实验结果
| 指标 | 数值 |
|------|------|
| Drug Ridge R² | **0.984** |
| 288K IEDB AUC | **0.80** (allele-aware) |
| MOE MAE (表位) | 0.389 (↓39.2%) |
| TCCIA circRNA验证 | r=0.888 |

## 工作流程

### Step 1: 选择模块

询问用户要使用的功能：
1. **药物预测** - 预测小分子药物疗效/毒性
2. **表位预测** - 预测MHC-表位结合
3. **circRNA评估** - 免疫原性/RNACTM仿真
4. **联合评估** - 5D综合评分
5. **训练模型** - 用自有数据训练
6. **运行前端** - 启动Streamlit界面

### Step 2: 执行

#### 药物预测
```bash
cd D:/confluencia-igem
PYTHONPATH=. streamlit run confluencia-2.0-drug/app.py

# CLI方式
confluencia drug predict --smiles "CC(=O)Oc1ccccc1C(=O)O"
confluencia drug props --smiles "CC(=O)Oc1ccccc1C(=O)O"
```

#### 表位预测
```bash
PYTHONPATH=. streamlit run confluencia-2.0-epitope/epitope_frontend.py

# CLI方式
confluencia epitope predict --sequence "SLYNTVATL" --allele "HLA-A*02:01"
```

#### circRNA评估
```python
from confluencia_cli.bridge import ConfluenciaBridge
bridge = ConfluenciaBridge()

# 免疫原性预测
scores = bridge.circrna_immunogenicity("ACGUACGUACGUACGU")

# RNACTM PK仿真
pk = bridge.rna_ctm_simulate(dose=5, freq=1, modification="pseudouridine")
```

#### 5D联合评估
```python
result = bridge.joint_evaluate({
    "smiles": "CC(=O)Oc1ccccc1C(=O)O",
    "epitope_seq": "SLYNTVATL",
    "mhc_allele": "HLA-A*02:01",
    "dose_mg": 200,
    "freq_per_day": 2,
    "treatment_time": 72
})
# 输出: Composite + 5维度评分
```

### Step 3: 数据验证

在以下情况请求用户确认：
- 使用真实数据训练
- 推送模型到社区hub
- 上传数据到社区池

## 关键发现

### Drug消融实验
| 配置 | R² | 说明 |
|------|-----|------|
| Full | 0.668 | Morgan FP过拟合 |
| **- Morgan FP** | **0.960** | 最佳！ |

**结论**: 小样本(N=200)下Morgan FP严重过拟合，线性模型更优

### MHC等位基因增强
| 配置 | AUC |
|------|-----|
| Baseline | 0.7406 |
| **+ MHC allele** | **0.8037** |

## 注意事项

1. **可及性优先**: 早期筛选本地CPU运行 > GPU付费墙后2%精度提升
2. **MHC-II实验性**: MHC-II预测未经独立验证，需谨慎解读
3. **无rm -rf**: 曾有数据丢失事故

## 相关记忆

- [[project_confluencia_bioinformatics]] - Bioinformatics投稿
- [[project_confluencia_accessibility]] - 可及性优先原则

## 引用

```bibtex
@software{confluencia2026,
  title={Confluencia: Adaptive MOE for circRNA Drug Discovery},
  year={2026},
  url={https://github.com/IGEM-FBH/confluencia}
}
```
