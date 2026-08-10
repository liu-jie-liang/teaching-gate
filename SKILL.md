---
name: "teaching-gate"
description: "Mandatory checkpoint: invoked by ask-coach or learning-coach when about to modify teaching files. Auto-executes missing verification (document check, experiments, open-source search), reports findings, waits for approval. Never self-invokes."
---

> {workspace} = 当前项目工作区根目录

# Teaching Gate

修改教学文件前的强制检查点。**被 ask-coach 或 learning-coach 触发后才执行，不自启。** 不被动阻塞——自动执行缺失的验证工作。

## 触发时机

**learning-coach 触发——分支 A 生成教学文件前，或收到以 `Use Skill: teaching-gate` 开头的 ask-coach 粘贴文本（涉及修改教学文件）时**。用户认为你即将跳过验证步骤。认真对待。不反驳。完整走完管线，等用户说"确认"。

## 执行要点

以下每条都是不可跳过的硬约束：

- **Step 0**：解析触发文本，提取知识点（作为覆盖范围的主 scope），不限于触发文本的问题类型
- **Ollama**：实验前 `curl` 检测，未启动则 `ollama serve`
- **Grep**：两轮搜索——第一轮 grep Step 0 提取的关键词；Step 4 验证后，根据验证结论做第二轮搜索，遍历所有受影响位置
- **用法多数派**：同一知识点存在 2+ 种用法时，统计各用法在开源项目中的使用数量，选多数派；报告给出计数
- **代码落地**：该知识点的边界情况/常见异常在教学区或完整模板必须有代码落地，无则标记需补代码
- **修改方案**：逐文件列出，标注是否需改动（无需改动也注明）

## 管线

Step 0 → 1 → 2 → 3 → 4 → 4.5 → 5 → 6 → 完整细节见 [PIPELINE.md](./PIPELINE.md)

## 关键原则

- 验证 = 先查文档 → 不确定才实验
- 禁止跨来源推断
- 门禁规则来自 GATE_RULES.md，不硬编码
