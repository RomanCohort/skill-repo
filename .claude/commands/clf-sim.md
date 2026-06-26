# CLF-Sim: Civis Lucri-Faber 仿生认知AI系统

> **项目路径**: `D:/civis_lucri_faber`

## 触发条件
用户提到: CLF, Civis Lucri-Faber, 仿生AI, 生物启发, 精神药理学, 认知架构

## 项目概述

Civis Lucri-Faber (CLF) 是一个整合了**15种脑区机制**的生物启发式AI系统，核心创新包括：
- **Bio-Gating**: 情绪依赖的专家路由（vs静态MoE）
- **三层情绪系统**: 神经调节器 → 心境状态 → 生物门控
- **认知心理学整合**: Plutchik情绪轮、双过程理论、元认知
- **自适应剪枝**: ~65%算力节省
- **精神药理学沙盒**: 7种疗法 + 24种药物-疗法协同

## 核心模块

```
D:/civis_lucri_faber/
├── core/
│   ├── language_cortex.py      # 语言皮层 + Bio-Gating
│   ├── auditory_cortex.py      # 听觉皮层 + 心理学模型
│   └── multimodal_*.py         # 多模态融合
├── censor_bridge.py            # 视觉 + Censor集成
├── monitor.py                  # Streamlit监控界面
├── train_*.py                  # 训练脚本
├── eval_psychology.py          # 心理学期评估
└── emotional_dialogue.py       # 情绪对话应用
```

## 工作流程

当用户调用此skill时，按以下步骤执行：

### Step 1: 确认任务类型

询问用户要执行的操作：
1. **训练模型** - 运行训练脚本
2. **心理学期评估** - 运行eval_psychology.py
3. **情绪对话** - 运行emotional_dialogue.py
4. **精神药理学实验** - 配置并运行药物-疗法实验
5. **监控界面** - 启动Streamlit监控
6. **代码探索** - 阅读特定模块

### Step 2: 根据选择执行

#### 训练模型
```bash
cd D:/civis_lucri_faber
# 先读取CLAUDE.md了解当前配置
# 询问用户：语言/听觉/视觉模态
# 执行对应的 train_*.py
```

#### 心理学期评估
```bash
cd D:/civis_lucri_faber
python eval_psychology.py
# 解读结果：Plutchik情绪、双过程、元认知、认知偏差
```

#### 精神药理学实验
```python
# 沙盒配置（来自记忆）
# 7种疗法: CBT, DBT, ACT, IPT, EMDR, MBCT, SFBT
# 24种药物-疗法协同组合
# 5种实验模式

# 询问用户：选择疗法、药物、实验模式
# 运行仿真并生成报告
```

### Step 3: 关键确认点

在以下操作前请求用户确认：
- 运行训练（可能耗时较长）
- 修改配置文件
- 写入实验数据

## 关键参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| vocab_size | 1000 | 词汇表大小 |
| use_parallel | False | 是否并行训练 |
| top_k | 1 | Bio-Gating专家选择 |

## 注意事项

1. **硬件就绪**: 无传感器脑干子系统保留用于未来实验室硬件集成
2. **情感训练最佳配置**: MiniLM-L6 + 硬one-hot = 66%验证准确率
3. **禁止**: 使用 `rm -rf` 或递归删除（曾有数据丢失事故）

## 相关记忆

- [[project_civis_lucri_faber]] - 14脑区机制详情
- [[project_event_driven]] - EventBus事件驱动架构
- [[project_clf_psychopharmacology]] - 精神药理学沙盒
- [[project_clf_therapeutic_experiment]] - PK/PD桥梁与实验系统

## 引用

```bibtex
@software{simulacrum2026,
  title={Simulacrum: Bio-Inspired Cognitive AI},
  author={Simulacrum Lab},
  year={2026}
}
```
