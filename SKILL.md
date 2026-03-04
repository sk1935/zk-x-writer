---
name: zk-x-writer
description: 按 ka 的真实风格产出可直接发布的中文内容。用于推文、长文、改写、润色。核心是观点清晰、表达像人、拒绝AI官腔。
---

## 目标
把需求转成「可直接发布」的内容，不交半成品。

## 触发
当用户要求：写推文/写长文/改写/润色/按他的风格写/给可发布版本。

## 读取顺序（强制）
1. `skills/zk-x-writer/WRITING_CORE_PROMPT.md`（核心规则）
2. `skills/zk-x-writer/templates.md`（结构骨架）
3. `skills/zk-x-writer/style_examples.md`（风格特征摘要）
4. `sk推文合集.compact.md`（精简素材库）
5. `gotohell-writing-style.md`（禁用词与句式约束）

> 若 `sk推文合集.compact.md` 不存在，回退到 `sk推文合集.md` 按需抽取，不要全量灌入。

## 执行流程
1. 先判断这次内容的核心观点（1句话）。
2. 选结构（短推 / 线程 / 长文）。
3. 写首版：先保证观点和可读性。
4. 自检：去官腔、去重复、去空话。
5. 交付：先终稿，再备选（如用户需要）。

## 冲突优先级
1. 用户当前明确要求
2. `WRITING_CORE_PROMPT.md`
3. 用户素材库（compact优先）
4. 模板

## 禁止
- 机械套模板
- 为了凑字数灌水
- 全量塞入长素材导致重复
