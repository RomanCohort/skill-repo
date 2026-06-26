# TorusFold: circRNA 3D结构预测

> **项目路径**: 待确认 (可能嵌套在其他项目中)

## 触发条件
用户提到: TorusFold, circRNA, 3D结构, RNA折叠, 结构预测, EGNN, 等变性

## 项目概述

TorusFold是circRNA 3D结构预测系统：

### 核心技术
- **EGNN**: 等变图神经网络
- **多尺度编码**: 序列到结构映射
- **Kabsch约束**: 结构对齐

### 当前状态
| 方案 | 验证损失 | 状态 |
|------|----------|------|
| S6 | 0.435 | ✅ 已收敛 |
| S3/S5 | - | ❌ 已弃用 |

## 工作流程

### Step 1: 确认任务

询问用户要执行的操作：
1. **训练模型** - 运行EGNN训练
2. **预测结构** - 输入序列预测3D
3. **评估性能** - 运行测试集评估
4. **代码探索** - 阅读模型代码

### Step 2: 执行

#### 训练模型
```bash
# 关键配置:
# - EGNN学习率上限: 1e-4
# - 5轮warmup预热
# - 归一化空间训练
# - Kabsch约束
```

#### 数据管道
```
IsRNAcirc + PDB → 扩展测试集
```

## 关键发现

### 训练陷阱 (来自记忆)
1. **归一化空间训练**: 必需
2. **Kabsch约束**: 必需
3. **等变性**: 必需
4. **学习率**: EGNN lr ≤ 1e-4 + 5-epoch warmup (1e-3会导致损失尖峰)

### 最佳配置
- MiniLM-L6 + 硬one-hot = 66%验证准确率 (情感训练)

## 注意事项

1. **数据位置**: 需要确认TorusFold实际路径
2. **GPU需求**: 训练需要GPU
3. **预处理**: 确保数据格式正确

## 相关记忆

- [[project_torusfold]] - 项目概述
- [[project_torusfold_expansion]] - 扩展测试集
- [[feedback_torusfold_training]] - 训练陷阱
- [[feedback_torusfold_scheme1_lr]] - 学习率修复

## 引用

```bibtex
@software{torusfold2026,
  title={TorusFold: circRNA 3D Structure Prediction},
  year={2026}
}
```
