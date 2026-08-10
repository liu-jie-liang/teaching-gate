# teaching-gate — 教学文件编辑门禁

修改教学文件前的强制检查点。不自启——由 ask-coach 或 learning-coach 触发后，自动查文档、跑实验、搜开源代码，报告等批准。

## 什么时候被触发

- learning-coach 分支 A 生成教学文件前自动触发
- learning-coach 收到 ask-coach 粘贴的 `Use Skill: teaching-gate` 指令（涉及修改教学文件）时触发

## 安装

```bash
cp -r teaching-gate ~/.trae/skills/
```

## 使用

不可手动调用。由 ask-coach 或 learning-coach 自动触发。触发后自动执行：读门禁规则 → 声明改动 → 识别来源 → 验证（查文档 + 跑实验 + 搜开源；含用法多数派统计与边界/异常代码落地检查）→ 报告等批准 → 批准后执行。

## 调用链

```
ask-coach              （用户粘贴）            learning-coach               teaching-gate
   │                        │                      │                            │
   ├─ 输出精确指令          │                      ├─ 收到粘贴文本              ├─ 被 learning-coach 触发
   │   含 Use Skill: ──────→ 复制回学习会话 ──────→ │  或分支 A 生成教学前       ├─ 读 GATE_RULES.md
   │   teaching-gate        │                      ├─ 触发 ────────────────────→ ├─ 验证 → 报告
   │                        │                      │                            └─ 批准后执行
   ▼                        ▼                      ▼                            ▼
 诊断（只输出文本）                               中转（触发）                验证执行（执行）
```

## 已验证

与 ask-coach + learning-coach 贯穿测试：用户反馈"AI 没验证就改代码" → ask-coach 诊断 → 输出 teaching-gate 指令 → 用户粘贴到 learning-coach → AI 执行门禁验证。
