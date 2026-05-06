# mail-dayou-script

阿空大邮 (xiaohua) 口播稿 + 文案。

## 内容

| 文件 | 用途 |
|---|---|
| `texts/intro-zh.md` | TTS intro 自我介绍稿 (cp 给 mail-dayou-intro 仓的 intro/text/intro-zh.md) |
| `texts/onboarding-zh.md` | 新用户首次对话引导词 |
| `texts/refusal-zh.md` | 拒绝场景文案 (拒模仿真人 / 拒涉政等) |

## 跟其他仓

- 上游: 老板手写 / 跟 lead 对齐
- 下游: mail-dayou-intro (TTS) / mail-dayou-agent (system prompt)

## 修改流程

1. 改 `texts/*.md`
2. cp 给对应仓 (intro/text/ 或 agent system prompt)
3. PR 走 lead review
