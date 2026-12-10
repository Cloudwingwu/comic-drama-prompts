# 漫剧提示词技能

`comic-drama-prompts` 把故事点子、小说或已有剧本推进到漫剧分镜、视觉资产和视频提示词。完整流程由创作者在 11 个节点分步审核。可从已通过的稿件起步，也可只要求角色图提示词、首尾帧或模型提示词。现有 56 份风格模板和 Seedance 2.0 / MiniMax H3 的写法都随包提供。

## 在不同 Agent 中使用

[获取 ZIP 技能包](技能发布/comic-drama-prompts.zip)

| 使用环境 | 导入方式 |
| --- | --- |
| WorkBuddy | 在技能页选「添加技能 → 上传技能」，选择 `comic-drama-prompts.zip`。 [WorkBuddy 技能说明](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) |
| 豆包工作 | 在支持导入的工作入口选择技能 ZIP，包根目录有 `SKILL.md`。 [豆包技能打包规范](https://open.doubao.com/document/doubao-developer-guide/skill-integration-guide) |
| Codex、DeepSeek Harness | 用本项目做工作目录，保留 `.agents/skills/comic-drama-prompts/`。也可以从 ZIP 解出同名技能文件夹，放进宿主支持的技能目录。 [Codex 技能](https://learn.chatgpt.com/docs/build-skills) · [DeepSeek Harness 技能](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md#local-discovery-priority) |
| 其他支持 Agent Skills 的工具 | 按工具的导入方式使用 ZIP，或把整份同名目录和 `references/` 一起放入技能路径。 [Agent Skills 规范](https://agentskills.io/specification) |
| 只有聊天入口 | 把[纯聊天启动指令](技能发布/纯聊天启动指令.md)复制到新会话，附上故事和素材。 |

## 第一句怎么说

```text
使用 comic-drama-prompts 按人工审核流程做一集漫剧。
从我给的小说里提炼选题和故事主线。先给我审，等我确认再写剧本。
每次出图或出视频前，展示当前制作单，等我明确确认本次范围。
```

用户负责每个关键节点的最终决定。带文件工具的 Agent 可以保存制作记录并续做。能实际生成或剪辑的宿主需接入用户选择的工具和账号，再按这一轮审核范围执行。只做文本时交付提示词、参考素材顺序和提交单。

[11 个审核节点](.agents/skills/comic-drama-prompts/references/人工审核流程.md) · [审核与放行规则](.agents/skills/comic-drama-prompts/references/审核与放行规则.md)
