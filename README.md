# teaching-gate — 教学文件编辑门禁

修改教学文件前的强制检查点。不自启——由 ask-coach 或 learning-coach 触发后，自动查文档、跑实验、搜开源代码，报告等批准。

## 什么时候被触发

- ask-coach 输出的精确指令以 `Use Skill: teaching-gate` 开头
- learning-coach 在生成教学文件前自动触发

## 安装

```bash
cp -r teaching-gate ~/.trae/skills/
```

## 使用

不可手动调用。由 ask-coach 或 learning-coach 自动触发。触发后自动执行：读门禁规则 → 声明改动 → 识别来源 → 验证（查文档 + 跑实验 + 搜开源）→ 报告等批准 → 批准后执行。

## 调用链

```
ask-coach                    teaching-gate              learning-coach
    │                             │                          │
    ├─ 输出精确指令               ├─ 被触发后自动执行          ├─ 分支 A 生成教学前
    │   含 Use Skill:    ───────→├─ 读 GATE_RULES.md         │   触发 ──────────→
    │   teaching-gate             ├─ 验证 → 报告              │
    │                             └─ 批准后执行               │
    ▼                             ▼                          ▼
  诊断                          验证执行                   生成教学文件
```

## 已验证

与 ask-coach + learning-coach 贯穿测试：用户反馈"AI 没验证就改代码" → ask-coach 诊断 → 输出 teaching-gate 指令 → 用户粘贴到 learning-coach → AI 执行门禁验证。
