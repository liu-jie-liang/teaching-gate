# PIPELINE — teaching-gate 完整执行管线

> L2 按需加载。teaching-gate 被触发后完整执行此管线。
> {workspace} = 当前项目工作区根目录

---

## 触发时机

ask-coach 输出 `Use Skill: teaching-gate` 指令，或 learning-coach 在生成教学文件前触发。用户认为你即将跳过验证步骤。认真对待。不反驳。完整走完管线，等用户说"确认"。

## Step 0: 解析触发文本

从 ask-coach 或 learning-coach 的触发文本中提取：涉及哪个知识点（关键词用于 grep）、哪个文件、违反哪条规则、期望状态是什么。这是后续 Step 2 做 grep 搜索和 Step 4 执行验证的基础。

## Step 1: 读门禁规则

读这份文件（不靠记忆）：

- `{workspace}/config/GATE_RULES.md` — 强制流程 + 禁止行为（项目工作区下的 config/ 目录）
- `{workspace}/config/ENV.md` — 运行环境（写 verify_XX.py 时直接用，不问用户，项目工作区下的 config/ 目录）
- `{workspace}/config/RULES.md` — 全部教学规则

## Step 2: 声明改动计划

在声明改动计划之前，先对教学三件套（`dayXX_teaching.py`、`dayXX_exercises.py`、`dayXX_solutions.py`）做 `grep` 搜索本次验证的知识点关键词（如 `finish_reason`），列出所有出现位置。改动计划必须覆盖全部位置，不能只改用户提及的那个行号。

简要回答：改哪些文件？改什么？为什么？

## Step 3: 识别涉及来源

查 `{workspace}/config/SOURCES.md`（项目工作区下的 config/ 目录），列出改动涉及哪些参考来源：

- 涉及哪些官方文档？
- 涉及哪些开源项目（本地路径）？
- 是否有禁止引用的来源？

## Step 4: 执行验证

对每个涉及的来源，自动执行验证（不问用户"要不要做"）：

**#1 文档确认：** 该来源的官方文档是否直接回答此改动涉及的问题？
  - 已查过且确认 → 通过
  - 没查过或不确定 → **立即用 WebFetch 获取文档**

**#2 本地实验：** 文档模糊或存在跨来源推断 → 运行 verify_XX.py 前先检测 Ollama 是否启动（`curl -s http://localhost:11434/api/tags`），未启动则先执行启动命令，再 **立即写 verify_XX.py 并运行**（环境见 ENV.md）

**#3 开源参考：** 涉及完整模板代码模式 → **搜 ≥2 个项目交叉验证**（本地路径见 SOURCES.md）

## Step 5: 汇总报告

汇总所有验证结果（表格形式），提出精确修改方案。最后问：

> 以上验证结果和修改方案，确认后我执行改动。

## Step 6: 执行修改（用户确认后）

用户明确说"确认"后才修改文件。修改时：

- 根据实际验证结果标注 `[官方文档]` 或 `[实验验证]`
- 改动范围涵盖三件套中该知识点的所有出现位置，但不新增知识点之外的无关改动

## 关键原则

门禁规则来自 `{workspace}/config/GATE_RULES.md`（项目工作区下的 config/ 目录），不硬编码在本 skill 中。

关键执行原则：
- **验证 = 先查文档 → 不确定才实验**（GATE_RULES.md 禁止行为 #3 + RULES.md 第十四条）
- **禁止跨来源推断**（GATE_RULES.md 禁止行为 #2）
- 实验脚本路径见 `{workspace}/config/GATE_RULES.md`（项目工作区下的 config/ 目录），环境见 ENV.md
