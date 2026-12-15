# sunp-skills

个人日常开发的 skill 集合。按 [工作场景](工作场景.md) 组织；编写规范见 [编写规范](编写规范.md)，通用表达规则见 [表达规范](表达规范.md)；编写与优化时参考的资料随各 skill 存放在其目录，索引见 [参考资料](参考资料.md)。

## Skills

| Skill | 对应场景 |
|---|---|
| [`sunp-init-docs`](sunp-init-docs/SKILL.md) | 在当前目录初始化 docs/ 与 docs/AGENTS.md，写入子目录维护规则 |
| [`sunp-doc-project`](sunp-doc-project/SKILL.md) | 生成项目现状文档 |
| [`sunp-doc-feature`](sunp-doc-feature/SKILL.md) | 生成指定功能现状文档 |
| [`sunp-doc-write`](sunp-doc-write/SKILL.md) | 把当前会话主题整理成文档 |
| [`sunp-doc-check`](sunp-doc-check/SKILL.md) | 文档表达、语法、风格与阅读体验审查 |
| [`sunp-code`](sunp-code/SKILL.md) | 编写、修改、审查 Java 代码时自动触发：审查 Java 风格或按需求编写、修复 |
| [`sunp-self-check`](sunp-self-check/SKILL.md) | 对任意内容端到端自查：自行判定类型，按对应要求核查、找错、出改法，确认后实施并按需复核 |
| [`sunp-multi-agent`](sunp-multi-agent/SKILL.md) | 派多个独立子代理按互补角度碰撞审查任意内容，核实汇总后经确认实施修正并换视角复检 |

除 `sunp-code` 为自动触发外，其余 skill 都是用户显式调用型，只能由用户输入 `/skill-name` 触发。`sunp-code` 在编写、修改、审查 Java 代码时自动执行。

## 日常调用顺序与接力关系

按两条主线顺序调用，前一步的产出是后一步的可选输入：

文档线：`sunp-init-docs` → `sunp-doc-project` → `sunp-doc-feature` → `sunp-doc-write` → `sunp-doc-check`

代码线：`sunp-code`（自动触发；审查模式产出问题清单 → 编写模式按清单修复 → 审查模式复检，在同一 skill 内闭环）

| Skill | 产出 | 消费方 | 消费什么 |
|---|---|---|---|
| `sunp-init-docs` | `docs/AGENTS.md` 的目录结构、命名与通用约束 | `sunp-doc-project`、`sunp-doc-feature`、`sunp-doc-write` | 输出目录约定与命名规则 |
| `sunp-doc-project` | 项目全景现状文档 | `sunp-doc-feature` | 功能清单、模块与源码位置，作为单功能定位背景 |
| `sunp-doc-feature` | 单功能画像文档 | `sunp-doc-check` | 画像文档初稿，做表达层审查与润色 |
| `sunp-doc-write` | 会话主题文档 | `sunp-doc-check` | 文档初稿，做表达层审查与润色 |
| `sunp-doc-check` | 分级问题清单与按需润色 | 用户 | 按建议改法决定改不改、怎么改 |
| `sunp-code` | 分级问题清单（审查模式）或代码改动（编写模式） | 用户；本 skill 的编写模式 | 审查清单由编写模式按「建议：〈改法〉」修复，改后由审查模式复检 |
| `sunp-self-check` | 通用端到端自查结论与按需修正后的内容 | 用户 | 对任意内容做单视角核查、找错与修正，作为交付前的通用把关 |
| `sunp-multi-agent` | 多视角核实后的分级问题清单与按需修正后的内容 | 用户 | 对高价值或高风险内容做多代理碰撞审查，换视角复核后交回 |

`sunp-self-check` 与 `sunp-multi-agent` 不属于上面两条主线，是独立的交付前把关环节：前者单视角、轻量，后者多视角交叉、适合高价值或高风险内容，由用户按内容重要性选用。

每个 skill 的产出都不强制流入下一环，是否接力由用户决定；用户手动触发每一步，下游 skill 自动定位并读取上游产出，但 skill 之间互不自动调用，每步的确认关卡保留。

## 加载

按所用 AI 工具的 skill 加载约定放置 skill 目录。本机已存在的 skills 目录（供参考）：`~/.config/opencode/skills`、`~/.agents/skills`、`~/.codex/skills`。
