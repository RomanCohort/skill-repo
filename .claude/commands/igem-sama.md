# IGEM-sama: AI虚拟主播系统

> **项目路径**: `D:/IGEM-sama`

## 触发条件
用户提到: IGEM-sama, 虚拟主播, VTuber, AI主播, ZerolanLiveRobot

## 项目概述

IGEM-sama是为IGEM-FBH团队开发的AI虚拟主播系统，基于ZerolanLiveRobot构建：

### 核心功能
- **RAG系统**: 检索增强生成，知识库问答
- **情感系统**: 情绪识别与表达
- **记忆系统**: 对话历史与长期记忆
- **自主行为**: 主动互动能力

### 技术栈
- ZerolanLiveRobot (基础框架)
- DeepSeek API (LLM后端)
- RAG + 情感分析 + 记忆管理

## 工作流程

### Step 1: 确认任务

询问用户要执行的操作：
1. **启动主播** - 运行IGEM-sama
2. **配置RAG** - 更新知识库
3. **调整情感** - 配置情感参数
4. **查看日志** - 分析运行数据
5. **代码探索** - 阅读模块代码

### Step 2: 执行

#### 启动主播
```bash
cd D:/IGEM-sama
# 查看README或启动脚本
# 确认DeepSeek API配置
```

#### 配置RAG
```python
# 添加知识库文档
# 更新向量数据库
# 测试检索效果
```

## 配置要点

### DeepSeek API
- 参考记忆: [[project_igem_sama_deepseek]]
- API密钥配置位置
- 模型参数设置

### 情感系统
- 情绪识别模型
- 表达映射规则
- 阈值调整

## 注意事项

1. **API密钥安全**: 不要提交到Git
2. **资源占用**: 需要GPU/大内存
3. **实时性要求**: 优化响应延迟

## 相关记忆

- [[project_igem_sama]] - 项目概述
- [[project_igem_sama_deepseek]] - DeepSeek配置

## 引用

```bibtex
@software{igemsama2026,
  title={IGEM-sama: AI VTuber System},
  author={IGEM-FBH Team},
  year={2026}
}
```
