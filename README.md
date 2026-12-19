# koubo-auto-edit · 口播视频智能剪辑 Skill

一个可安装的 Agent Skill：输入口播素材、字幕文稿（可选对标视频与包装参考），产出一份可直接驱动剪映执行的结构化剪辑决策脚本，覆盖粗剪去水词、三级文字层级、画面匹配排版、音效设计与节奏卡点。默认按抖音口播档执行。

## 目录结构

```
doubao-koubo-editor/
├── SKILL.md                          # 主入口（含 frontmatter）
└── references/
    └── doubao-preset.md              # 抖音默认档 + 完整 JSON 结构 + 失败边界
```

## 安装到豆包工作（推荐）

前置：豆包客户端/网页版 → 切换到「工作模式」→ 选择「本地电脑」，先开始一次任务让客户端创建工作区。

**方式 A — 一句话自动安装**（把仓库换成你自己的 GitHub 地址）：

> 请安装这个 GitHub 仓库里的 skill：https://github.com/ziyi-95/doubao-koubo-editor
> 按 SKILL.md 的 frontmatter 注册为可用技能，并验证它能被检索到。

**方式 B — 终端命令**（在豆包工作对话里让它执行）：

> 帮我在终端执行：npx skills add https://github.com/ziyi-95/doubao-koubo-editor

**验证**：新建任务，问「你有哪些可用的 skill？」，回复里出现 `koubo-auto-edit` 即安装成功。

## 安装到 WorkBuddy / Claude Code / Cursor 等

同一份 skill 遵循社区统一标准，安装方式通用：

```
npx skills add https://github.com/ziyi-95/doubao-koubo-editor
```

或手动把整个 `doubao-koubo-editor/` 目录放到对应宿主的用户技能目录：
- WorkBuddy：`~/.workbuddy/skills/`
- Claude Code：`~/.claude/skills/`
- Codex / Cursor / OpenCode：`~/.agents/skills/`

## 使用

安装后，新建对话直接给素材和文稿：

> 按抖音口播档，用 koubo-auto-edit 处理这段口播：[上传 voiceover] 文稿见附件。

产出 JSON 脚本后，字段直接映射剪映能力：`rough_cut`→粗剪、`text_hierarchy`→字幕层级、`visual_plan`→画面排版、`sound_design`→音效卡点。

## 换平台

只需改 SKILL.md 默认档四项（安全区 / 单行字数 / 时长区间 / 字幕习惯），详细参数在 `references/doubao-preset.md` 的 2.4 表。

## 注意

- 本 skill 只做规划与决策，不直接操作剪映时间线；执行需借助剪映接口或人工导入脚本。
- 每次剪辑决策都带 `reason`，方便逐条修改。
