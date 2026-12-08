---
name: sunp-init-docs
description: 在新项目的当前目录初始化 docs/ 与 docs/AGENTS.md，写入 docs 子目录维护规则。
disable-model-invocation: true
license: MIT
metadata:
  language: zh-CN
  audience: all-developers
---

# docs 目录初始化

## 用途与边界

在新项目的当前目录初始化 `docs/` 与 `docs/AGENTS.md`，写入 docs 子目录的维护规则：预设目录清单、命名规则、何时新建，以及三条通用质量约束。只做脚手架与这部分规则内容，不生成业务文档。

- 只在用户显式调用 `/sunp-init-docs` 时执行，不自动触发。
- 只创建 `docs/` 与 `docs/AGENTS.md`；不创建子目录骨架，不建根目录 `AGENTS.md`，不改动其他文件。
- 内容用简体中文；不写自动触发词，不标注各目录由哪个 doc skill 产出。
- 不做新项目判定：在当前工作目录直接执行。

## 流程

复制下列清单逐项推进，每项完成后再进入下一项：

```
- [ ] 确认当前目录：在项目根目录运行，目标目录为当前工作目录
- [ ] 扫描已有约定：检查 docs/ 是否存在、是否已有 AGENTS.md；docs/ 下已有带编号的顶层目录时视为已有约定
- [ ] 生成规则文本：已有约定时按现有目录名与编号风格生成清单，否则用 references/rules.md 的预设清单，保留标记块
- [ ] 写入 docs/AGENTS.md：不存在则创建 docs/（如不存在）与文件；存在则按 references/rules.md 的标记块规则处理
- [ ] 自检：只创建/改动 docs/AGENTS.md；内容为中文；标记块成对且唯一；块外内容未被改动
- [ ] 不合格则修正并复检
- [ ] 交付：说明写入方式（新建/替换/追加）、生成文件路径、沿用了哪条约定、跳过项及原因、待确认事项
```

## 规则导航

- [`references/rules.md`](references/rules.md)：`docs/AGENTS.md` 规则模板、标记块约定与重复执行时的处理方式。
