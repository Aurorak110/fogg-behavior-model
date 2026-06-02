# fogg-behavior-model

B.J.福格《福格行为模型》(Tiny Habits) 的可执行 AI Skill。

把"我为什么做不到"和"怎么养成习惯"两个问题，提炼成结构化、可执行的指导。

核心引擎：**B=MAP** — 行为只在动机(M)、能力(A)、提示(P)同时满足时才发生。

## 覆盖场景

| 场景 | 例子 |
|---|---|
| 行为诊断 | "我又没坚持" / "为什么我做不到X" |
| 习惯设计 | "帮我养成X习惯" / "怎么让自己坚持" |
| 焦点地图 | "我想X但不知道从哪开始" |
| 终止坏习惯 | "停不下来的刷手机/熬夜" |
| 帮他人改变 | "帮孩子/团队养成X习惯" |
| 反自责 | "我是不是意志力太差了" |

## 安装

**Claude Code**
```bash
git clone https://github.com/Aurorak110/fogg-behavior-model.git \
  ~/.claude/skills/fogg-behavior-model
```

**Cursor**
```bash
git clone https://github.com/Aurorak110/fogg-behavior-model.git \
  ~/.cursor/skills/fogg-behavior-model
```

## 文件结构

```
SKILL.md                    入口：B=MAP引擎 + 意图路由表 + 术语速查
references/
├── map-engine.md           诊断三步骤 / 终止坏习惯 / 动机波浪 / 反自责
├── habit-design.md         微习惯化 / 锚点配方(ABC) / 庆祝原则 / 珍珠习惯
├── focus-map.md            愿望→行为集群→焦点地图→黄金行为
└── group-design.md         帮他人/团队/孩子改变的设计原则
```

## 致谢

方法论来自 B.J.福格《福格行为模型》(Tiny Habits，2020)，斯坦福大学行为设计实验室。本仓库是对其方法的结构化提炼与工具化，忠于原著框架，不编造内容。

## License

MIT
