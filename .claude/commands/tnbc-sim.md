# TNBC-Sim: 仿生TNBC模拟系统

> **项目路径**: `D:/tnbc_simulacrum`

## 触发条件
用户提到: TNBC, 三阴性乳腺癌, 肿瘤模拟, TME, 肿瘤微环境, Simulacrum

## 项目概述

TNBC Simulacrum是基于CLF架构的三阴性乳腺癌仿生模拟系统：

### 核心模块
- **肿瘤模块**: 肿瘤生长与进化
- **TME模块**: 肿瘤微环境模拟
- **治疗模块**: 治疗方案模拟
- **生物标志物**: 标志物追踪
- **临床模块**: 临床终点预测

### 架构基础
- Civis Lucri-Faber (CLF) 仿生架构
- 事件驱动EventBus
- 14脑区机制

## 工作流程

### Step 1: 确认任务

询问用户要执行的操作：
1. **运行模拟** - 启动TNBC仿真
2. **配置参数** - 设置肿瘤/治疗参数
3. **分析结果** - 查看模拟输出
4. **代码探索** - 阅读模块代码

### Step 2: 执行

```bash
cd D:/tnbc_simulacrum
# 查看README和配置文件
# 运行模拟脚本
# 分析输出结果
```

## 关键参数

| 参数 | 说明 |
|------|------|
| 肿瘤初始大小 | mm³ |
| 生长速率 | 指数参数 |
| 治疗方案 | 药物/剂量/频率 |
| TME参数 | 免疫细胞比例等 |

## 注意事项

1. **项目状态**: 规划中/框架搭建阶段
2. **硬件需求**: 可能需要GPU
3. **数据依赖**: 需要真实临床数据校准

## 相关记忆

- [[project_tnbc_simulacrum]] - 项目概述
- [[project_civis_lucri_faber]] - CLF架构基础

## 引用

```bibtex
@software{tnbcsimulacrum2026,
  title={TNBC Simulacrum: Bio-Inspired TNBC Simulation},
  year={2026}
}
```
