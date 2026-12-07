---
name: sunp-code-write
description: >
  按用户明确给出的需求编写或修改代码，并让代码风格符合用户预期。
  Use when 需求明确的写代码、改代码或按问题清单修复代码场景；需求含糊时先问清楚。
  Triggers: '写代码', '改代码', '修复代码', '按建议改代码'.
license: MIT
metadata:
  language: zh-CN
  audience: all-developers
---

# 代码编写

## 用途与边界

本 skill 由模型在需求明确时自动触发。按用户已经说清的需求编写或修改代码，只做明确要求的内容；代码风格按用户预期执行。需求含糊时先问清楚，不擅自补需求。

需求由用户在调用时给出；风格约束见规则导航。

## 流程

复制下列清单逐项推进：

```
- [ ] 确认需求：以用户本次给出的明确要求为准；需求含糊时先问清楚
- [ ] 读取风格约束：读取 references/style.md
- [ ] 按约束实现：逐项套用 references/scope.md，风格按已读取的 style.md 约束
- [ ] 修复类需求：按 `sunp-code-style` 问题清单与「建议：<改法>」实施，改后自检仍符合风格
- [ ] 自检：按需求边界与风格约束逐项检查，不合格则修正并复检
- [ ] 交付：列出改动的文件路径、改动范围、跳过项及原因、待确认事项
```

## 规则导航

- [`references/style.md`](references/style.md)：写作风格约束，从 `sunp-code-style/references/java.md` 改写，变更时同步
- [`references/scope.md`](references/scope.md)：需求边界——只做用户明确要求、最小充分实现、不预留、移除未使用，以及修复类需求的处理边界。
