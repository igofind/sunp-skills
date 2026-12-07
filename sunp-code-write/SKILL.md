---
name: sunp-code-write
description: 按用户明确给出的需求编写或修改代码，并让代码风格符合用户预期。
disable-model-invocation: true
license: MIT
metadata:
  language: zh-CN
  audience: all-developers
---

# 代码编写

## 用途与边界

按用户已经说清的需求编写或修改代码，只做明确要求的内容；代码风格按用户预期执行。只在用户显式调用 `/sunp-code-write` 时执行，不自动触发。

需求由用户在调用时给出，本 skill 不另做需求澄清；风格细则引用 `sunp-code-style`，本 skill 不重复维护一份。

## 流程

复制下列清单逐项推进：

```
- [ ] 确认需求：以用户本次给出的明确要求为准
- [ ] 读取风格规则：读取 ../sunp-code-style/references/general.md 与 java.md
- [ ] 按约束实现：逐项套用 references/scope.md，风格按已读取的 code-style 规则
- [ ] 自检：逐项检查，不合格则修正并复检
- [ ] 交付：列出改动范围、跳过项及原因、待确认事项
```

## 规则导航

- [`references/scope.md`](references/scope.md)：需求边界——只做明确要求、最小充分实现、不预留、移除未使用。

## 自检与交付

按需求边界与已读取的风格规则逐项自检，任一项不合格就当场修正并复检。交付说明列出改动的文件路径、改动范围、跳过项及原因、待确认事项。
