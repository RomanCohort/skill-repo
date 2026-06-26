# Skill Repository

个人研究项目Claude Code Skill集合，每个skill封装一个项目的核心工作流。

## 安装

```bash
# 方法1: 复制到全局commands目录
cp .claude/commands/*.md ~/.claude/commands/

# 方法2: 设置环境变量（推荐）
export CLAUDE_COMMANDS_DIR="/d/skill-repo/.claude/commands"
```

## Skill列表

| Skill | 项目 | 功能 |
|-------|------|------|
| `/clf-sim` | Civis Lucri-Faber | 仿生认知AI + 精神药理学沙盒 |
| `/censor-mer` | CENSOR | 微表情识别双通路系统 |
| `/confluencia` | Confluencia | circRNA药物发现多任务平台 |
| `/igem-sama` | IGEM-sama | AI虚拟主播系统 |
| `/tnbc-sim` | TNBC Simulacrum | 仿生TNBC模拟 |
| `/torusfold` | TorusFold | circRNA 3D结构预测 |

## 使用方式

在Claude Code中直接输入skill名称即可触发，AI会：
1. 加载项目上下文
2. 询问具体任务
3. 执行并在关键步骤请求确认

## 项目映射

| 项目 | 路径 | README |
|------|------|--------|
| CLF | D:/civis_lucri_faber | [README.md](D:/civis_lucri_faber/README.md) |
| CENSOR | D:/censor | [README.md](D:/censor/README.md) |
| Confluencia | D:/confluencia-igem | [README.md](D:/confluencia-igem/README.md) |
| IGEM-sama | D:/IGEM-sama | - |
| TNBC | D:/tnbc_simulacrum | - |
