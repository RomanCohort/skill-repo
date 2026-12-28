# Skill Repository

一组 Claude Code 技能。每个技能对应一个研究项目，用来加载该项目的上下文，再按任务往下做。

## 包含的技能

| 技能 | 用途 | 相关公开仓库 |
| --- | --- | --- |
| `/clf-sim` | 生物启发式认知架构实验 | [civis_lucri_faber](https://github.com/RomanCohort/civis_lucri_faber) |
| `/censor-mer` | 微表情识别 | [Censor-MER](https://github.com/RomanCohort/Censor-MER) |
| `/confluencia` | circRNA 药物发现计算平台 | [confluencia](https://github.com/RomanCohort/confluencia) |
| `/igem-sama` | iGEM 虚拟主播 | [Archiva](https://github.com/RomanCohort/Archiva) |
| `/tnbc-sim` | 三阴性乳腺癌与肿瘤微环境仿真 | [Confluencia-3.0](https://github.com/RomanCohort/Confluencia-3.0) |
| `/torusfold` | circRNA 三维结构预测 | [TorusFold-scheme2-rl](https://github.com/RomanCohort/TorusFold-scheme2-rl) |

技能文件在 `.claude/commands/`。其中几份仍写着本机路径，例如 `D:/civis_lucri_faber`。在另一台机器上使用前，先把这些路径改成你自己的克隆位置。

## 安装

把命令文件复制到 Claude Code 的全局命令目录：

```bash
git clone https://github.com/RomanCohort/skill-repo.git
cp skill-repo/.claude/commands/*.md ~/.claude/commands/
```

也可以让 Claude Code 直接读取本仓库的命令目录：

```bash
export CLAUDE_COMMANDS_DIR="$PWD/skill-repo/.claude/commands"
```

把路径换成你实际克隆的位置。

## 使用

在 Claude Code 里输入技能名。技能会先载入对应项目的背景，再询问这次要做的具体任务。关键步骤需要确认后才会继续。

各项目的安装和运行方式以对应仓库的 README 为准。

## 许可证

见 [LICENSE](LICENSE)。
