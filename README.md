# Harness OS

Harness OS 是一套项目协作技能。用户在主线程提出目标，由主线程汇总研究、安排执行、检查交付，并在获得授权后写回项目记录。

## 仓库内容

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 技能入口、功能菜单和执行规则 |
| [agents/openai.yaml](agents/openai.yaml) | 显示名称、默认提示词和调用设置 |
| [references/](references/) | 项目定位、任务路由、能力边界、会话管理和异常处理 |
| [evals/evals.json](evals/evals.json) | 38 个评估用例，包含输入、预期输出和检查项 |

## 恢复到本地

此仓库按原目录结构保存了技能的 8 个文件。在新设备上，将仓库克隆到技能目录 `~/.codex/skills/harness-os/`，确保 `SKILL.md` 直接位于该目录下。若该位置已有技能，请先比较版本。

**外部依赖**　技能原文保留了本机绝对路径。中央方法库及其中的 `harness-os/00-start-here/instruction-router.md` 未随技能收录。使用依赖这些文件的功能前，先确认方法库已恢复，并核对 `SKILL.md`、`references/` 和 `evals/` 中指向 `07_HandoffOS` 的路径。

恢复具体项目的上下文还需要该项目自己的 `AGENTS.md` 和 `handoff/START_HERE.md`。会话读取、创建、重命名等操作取决于当前客户端提供的工具和权限。
