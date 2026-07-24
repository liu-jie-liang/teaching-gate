# PIPELINE — teaching-gate 完整执行管线

> L2 按需加载。teaching-gate 被触发后完整执行此管线。

---

## When invoked

ask-coach 输出 `Use Skill: teaching-gate` 指令，或 learning-coach 在生成教学文件前触发。用户认为你即将跳过验证步骤。认真对待。不反驳。完整走完管线，等用户说"go ahead"。

## Step 1: Read gate rules from disk

读这份文件（不靠记忆）：

- `./config/GATE_RULES.md` — 强制流程 + 禁止行为
- `./config/ENV.md` — 运行环境（写 verify_XX.py 时直接用，不问用户）

## Step 2: State planned action

简要回答：改哪些文件？改什么？为什么？

## Step 3: Identify affected sources

查 `./config/SOURCES.md`，列出改动涉及哪些参考来源：

- 涉及哪些官方文档？
- 涉及哪些开源项目（本地路径）？
- 是否有禁止引用的来源？

## Step 4: Run verifications

对每个涉及的来源，自动执行验证（不问用户"要不要做"）：

**#1 文档确认：** 该来源的官方文档是否直接回答此改动涉及的问题？
  - 已查过且确认 → 通过
  - 没查过或不确定 → **立即用 WebFetch 获取文档**

**#2 本地实验：** 文档模糊或存在跨来源推断 → **立即写 verify_XX.py 并运行**（环境见 ENV.md）

**#3 开源参考：** 涉及完整模板代码模式 → **搜 ≥2 个项目交叉验证**（本地路径见 SOURCES.md）

## Step 5: Report findings

汇总所有验证结果（表格形式），提出精确修改方案。最后问：

> 以上验证结果和修改方案，确认后我执行改动。

## Step 6: Apply (only after user says yes)

用户明确同意后才修改文件。修改时：

- 根据实际验证结果标注 `[官方文档]` 或 `[实验验证]`
- 不添加用户没要求的额外改动

## Critical rules

门禁规则来自 `./config/GATE_RULES.md`，不硬编码在本 skill 中。

关键执行原则：
- **验证 = 跑代码实验**，不是只查文档（GATE_RULES.md 禁止行为 #3）
- **禁止跨来源推断**（GATE_RULES.md 禁止行为 #2）
- 实验脚本路径见 `./config/GATE_RULES.md`，环境见 ENV.md
