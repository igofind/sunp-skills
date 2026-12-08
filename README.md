# sunp-skills

个人日常开发的 skill 集合。按 [工作场景](工作场景.md) 组织；编写规范见 [编写规范](编写规范.md)；编写与优化时参考的资料随各 skill 存放在其目录，索引见 [参考资料](参考资料.md)。

## Skills

| Skill | 对应场景 |
|---|---|
| [`sunp-init-docs`](sunp-init-docs/SKILL.md) | 初始化新项目 docs/ 与 docs/AGENTS.md，写入子目录维护规则 |
| [`sunp-doc-project`](sunp-doc-project/SKILL.md) | 生成项目现状文档 |
| [`sunp-doc-feature`](sunp-doc-feature/SKILL.md) | 生成指定功能现状文档 |
| [`sunp-doc-write`](sunp-doc-write/SKILL.md) | 把当前会话主题整理成文档 |
| [`sunp-doc-check`](sunp-doc-check/SKILL.md) | 文档表达、语法、风格与阅读体验审查 |
| [`sunp-code-style`](sunp-code-style/SKILL.md) | 代码风格审查：按语言触发规则，输出分级问题清单 |
| [`sunp-code-write`](sunp-code-write/SKILL.md) | 按明确需求写代码或按问题清单修复，风格引用 `sunp-code-style` |

## 加载

按所用 AI 工具的 skill 加载约定放置 skill 目录。本机已存在的 skills 目录（供参考）：`~/.config/opencode/skills`、`~/.agents/skills`、`~/.codex/skills`。
