---
name: sunp-init-docs
description: 在新项目的当前目录初始化 docs/ 与 docs/AGENTS.md，写入 docs 子目录维护规则。
disable-model-invocation: true
license: MIT
metadata:
  language: zh-CN
  audience: all-developers
  opencode/autoinvoke: false
---

# docs 目录初始化

## 用途与边界

本 skill 只在用户显式调用 `/sunp-init-docs` 时执行，不自动触发。在新项目的当前目录初始化 `docs/` 与 `docs/AGENTS.md`，写入 docs 子目录的维护规则：预设目录清单、命名规则、何时新建，以及三条通用质量约束。只做脚手架与这部分规则内容，不生成业务文档。

- 只创建 `docs/` 与 `docs/AGENTS.md`；不创建子目录骨架，不建根目录 `AGENTS.md`，不改动其他文件。
- 内容用简体中文；不写自动触发词，不标注各目录由哪个 doc skill 产出。
- 不做新项目判定：在当前工作目录直接执行。

## 协作关系

- 产出：`docs/AGENTS.md` 的目录结构、命名规则与通用约束，供后续文档类 skill 沿用输出路径。
- 消费：当前工作目录的现状——是否已有 `docs/` 与 `AGENTS.md`、`docs/` 下是否已有带编号的顶层目录。
- 下游：`sunp-doc-project`、`sunp-doc-feature`、`sunp-doc-write` 读取其中的目录约定确定写入位置。

## 输入解析

本 skill 不接受主题或路径参数；随调用附带的文字不参与执行。目标固定为当前工作目录，阶段一核对当前目录是否为项目根目录。

## 流程

复制下列清单逐项推进：

阶段一：确认输入
- [ ] 确认当前目录：在项目根目录运行，目标目录为当前工作目录
- [ ] 扫描已有约定：检查 `docs/` 是否存在、是否已有 `AGENTS.md`；`docs/` 下已有带编号的顶层目录时视为已有约定
- [ ] 确认生成方式：已有约定时按现有目录名与编号风格生成清单，否则用 `references/rules.md` 的预设清单

阶段二：执行
- [ ] 生成规则文本：按确认的方式改写目录结构表，其余章节保持不变，保留标记块
- [ ] 写入 `docs/AGENTS.md`：不存在则创建 `docs/`（如不存在）与文件；存在则按 `references/rules.md` 的标记块规则处理

阶段三：自检反馈环
- [ ] 逐项自检：只创建或改动 `docs/AGENTS.md`；内容为中文；标记块成对且唯一；块外内容未被改动
- [ ] 任一项不合格，回到阶段二修正后重新自检，直到全部合格

阶段四：交付
- [ ] 按「输出」节说明写入方式、生成文件路径、沿用的约定、跳过项及原因、待确认事项

## 规则导航

- [`references/rules.md`](references/rules.md)：`docs/AGENTS.md` 规则模板、标记块约定与重复执行时的处理方式

## 输出

```
👉 交付说明
- 写入方式：新建 / 替换 / 追加
- 生成文件路径：<docs/AGENTS.md>
- 沿用约定：预设清单 / 现有目录名与编号风格
- 跳过项及原因：<无则写「无」>
- 待确认事项：<无则写「无」>
```
