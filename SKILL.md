---
name: "teaching-gate"
description: "Mandatory checkpoint: invoked by ask-coach or learning-coach when about to modify teaching files. Auto-executes missing verification (document check, experiments, open-source search), reports findings, waits for approval. Never self-invokes."
---

> {workspace} = 当前项目工作区根目录

# Teaching Gate

修改教学文件前的强制检查点。**被 ask-coach 或 learning-coach 触发后才执行，不自启。** 不被动阻塞——自动执行缺失的验证工作。

## Pipeline

### Step 1: 读门禁规则

- `{workspace}/config/GATE_RULES.md` — 强制流程 + 禁止行为（项目工作区下的 config/ 目录）
- `{workspace}/config/ENV.md` — 运行环境（写实验脚本直接用，项目工作区下的 config/ 目录）
- `{workspace}/config/RULES.md` — 全部教学规则

### Step 2: 声明改动计划

改哪些文件？改什么？为什么？

### Step 3: 识别涉及来源

查 `{workspace}/config/SOURCES.md`（项目工作区下的 config/ 目录）：哪些官方文档？哪些开源项目？有没有禁止引用的源？

### Step 4: 执行验证

- **文档确认**：该来源官方文档是否直接回答？没查过 → WebFetch
- **本地实验**：文档模糊 → 写 `verify_XX.py` 并运行（环境见 ENV.md）
- **开源参考**：涉及完整模板 → 搜 ≥2 个项目交叉验证（路径见 SOURCES.md）

### Step 5: 汇总报告

表格形式汇总验证结果，提精确修改方案，等用户说"确认"。

### Step 6: 执行修改

用户明确说"确认"后才修改文件。根据验证结果标注 `[官方文档]` 或 `[实验验证]`。改动覆盖知识点全部位置，不加无关改动。

## 关键原则

- 验证 = 先查文档 → 不确定才实验
- 禁止跨来源推断
- 门禁规则来自 GATE_RULES.md，不硬编码

> 完整执行细节见 [PIPELINE.md](./PIPELINE.md)
