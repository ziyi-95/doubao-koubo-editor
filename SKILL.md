---
name: koubo-auto-edit
description: 口播视频智能剪辑助手（执行型）。输入口播素材、字幕文稿、可选对标视频与包装参考，直接生成并运行剪映脚本（JyProject API），产出一份可用的剪映草稿，覆盖粗剪去水词、三级文字层级、画面节奏（智能变焦/B-roll/转场）、音效卡点、错字校对与字幕对齐。当用户提出口播视频剪辑、去水词、字幕层级、画面包装、音效卡点、对口播素材做精剪等需求时使用。默认按抖音口播档执行。依赖 jianying-editor skill。
agent_created: true
---

# 口播视频智能剪辑（执行型 v2）

## 用途

把口播素材与文稿，直接变成一份**能在剪映里打开的草稿**。你不是产出"给人类看的剪辑方案"，而是**生成并运行一段 Python 脚本**，通过 `JyProject` API 完成粗剪、字幕、画面、音效，最后 `project.save()` 落盘成草稿。用户打开剪映即可看到并二次精修。

**与 v1 的关键区别**：v1 只输出 JSON 规划、让用户自己去剪映执行——这正是成片粗糙的原因（规划没有被落地）。v2 要求你**实际写出脚本、实际运行、实际产出草稿**。

## 前置依赖（开工前检查）

1. **jianying-editor skill 已安装**（提供 `JyProject` API）。若未安装，先让它安装：
   `git clone https://github.com/isYangs/jianying-editor-skill.git <workspace>/skills/jianying-editor && pip install -r requirements.txt`
2. 通过环境变量 `JY_SKILL_ROOT` 或常见路径探测 skill 根目录（见下方脚本骨架）。
3. 主素材是**竖屏**时，项目必须 `JyProject(name, width=1080, height=1920)`，否则出黑边。
4. 剪映 5.9 或更低版本才能自动导出；草稿生成不需要特定版本。
5. 剪辑脚本必须放在**用户项目根目录**（如 `scripts/`），禁止写进 skill 安装目录。

## 输入

| 参数 | 必填 | 类型 | 说明 |
|------|------|------|------|
| `voiceover` | 是 | 视频 / 音频 | 含人声的口播原始素材 |
| `script` | 是 | 纯文本 / SRT / VTT | 逐句文稿，**这是字幕唯一可信来源** |
| `reference_video` | 否 | 视频 | 对标视频，用于提取包装规则 |
| `packaging_ref` | 否 | 图片 / 视频 / 文本 | 品牌色、字体、版式规范 |

可选参数（未给取默认）：`aspect_ratio=9:16`、`platform=抖音`、`target_duration=60s`、`tone` 由文稿推断。缺 `voiceover` 或 `script` 时停止询问，不臆造。

## 核心原则

1. **执行优先**：产出可运行的脚本并运行它，产出真实草稿；不要用一段"方案描述"代替执行。
2. **文稿为准**：字幕文字一律以 `script` 为准，逐字校对后才上屏；**禁止**直接用语音识别结果（会把"这笔账"识别成"文笔账"这类错字）。
3. **画面必须动**：固定机位口播是最大忌讳。每一句都要有画面变化——智能变焦、B-roll、图标、特写至少要落一种。
4. **三级分层**：标题 / 正文 / 强调分三条轨道、三个位置、三种字号，不允许混在一层。
5. **可回退**：所有决策写进脚本注释；用户要改某一处，只改对应片段重存，不整片重跑。

## 执行流程

按顺序执行。阶段 0 条件触发；阶段 1–4 落到脚本；阶段 5 校验后 `project.save()`。

### 阶段 0 — 校对与对齐（错字与对齐专项，先做）

1. 逐句校对 `script`：修正同音字/专名/数字错误（如"这笔账"不能写成"文笔账"）。**校对后的文稿是唯一上屏文本**。
2. 若 `script` 无时间轴，先用语音活动检测或素材时长均分，为每句生成 `time_in` / `time_out`，再人工可校准。
3. 建立"句表"：每句 = `{id, text, time_in, time_out, emphasis[], visual_hint}`。后续所有阶段都基于这张表，保证字幕、画面、音效三者时间码一致。

### 阶段 1 — 粗剪（去水词 / 无效停顿 / 重复）

- 水词：嗯、啊、呃、那个、就是、然后、其实、可以说、对吧、那么、所以说、反正等口头填充词。
- 无效停顿：>0.8s 且无语义/情绪价值者删；情绪停顿、强调前蓄势、转场留白保留。
- 重复表达：相邻同义句、口头禅复现，保留信息最完整的一次。
- **落地方式（推荐）**：据要保留的时间区间，用 ffmpeg 把原片切成多个片段文件，再按顺序 `add_media_safe` 逐段导入时间线；字幕句表按新时间线同步平移时间码。这样删减真实生效，不是"只标记不执行"。

### 阶段 2 — 三级文字层级（专项）

用 `add_text_simple` 建三条独立轨道，每句按句表落位：

```python
from pyJianYingDraft import ClipSettings

# 正文层：逐句字幕，底部，白字
project.add_text_simple(text=body, start_time=t_in, duration=dur,
    track_name="Body", clip_settings=ClipSettings(transform_y=-0.8),
    font_size=9.0, color_rgb=(1, 1, 1))

# 标题层：全片 1–3 个，顶部，大字高对比；首个落在 0–3s 作钩子
project.add_text_simple(text=title, start_time=t_in, duration=dur,
    track_name="Title", clip_settings=ClipSettings(transform_y=0.8),
    font_size=18.0, color_rgb=(1, 0.85, 0.2), anim_in="打字机_I")

# 强调层：关键词/数字/结论，中上部，对比色放大，每句 2–3 词
project.add_text_simple(text=kw, start_time=t_in, duration=dur,
    track_name="Emphasis", clip_settings=ClipSettings(transform_y=0.45),
    font_size=13.0, color_rgb=(0.2, 1, 0.9))
```

- `transform_y`：`0.8` 顶部标题、`0.45` 强调、`-0.8` 底部正文——三层严格分离，不重叠。
- 字号：标题 16–20、强调 12–14、正文 8–10（这是 scale factor，非像素）。
- 颜色：正文用白色；标题/强调用与背景对比的品牌色（黄/青/橙），色值取 `packaging_ref` 或默认。
- 标题层全片 1–3 个，每行正文 ≤15 字、一行一意，强调优先数字与结论。
- 想要花字质感用 `add_styled_text(text, style_id, start_time, duration, transform_y)`，style_id 查 `data/cloud_text_styles.csv`。

### 阶段 3 — 画面节奏（专项，最致命项）

固定机位口播必须让画面动起来。每句至少落一种手段，优先用前两种：

**手段 A — 智能变焦（Ken Burns，无需额外素材）**：对主视频按句加缩放关键帧，制造景别变化。时间单位是**微秒**（1s = 1,000,000us）。

```python
from pyJianYingDraft import KeyframeProperty as KP
seg = project.add_media_safe(video_path, start_time=t_in, duration=dur)
s = int(t_in_seconds * 1_000_000); e = s + int(dur_seconds * 1_000_000)
seg.add_keyframe(KP.uniform_scale, s, 1.0)   # 句首正常
seg.add_keyframe(KP.uniform_scale, e, 1.15)  # 句尾推近 15%
# 情绪/结论句推到 1.3；下一句回到 1.0，形成"呼吸感"
# 可叠加 position_x / position_y 做轻微平移
```

- 规则：普通句 1.0→1.15；数字/结论/情绪句 1.0→1.3（特写）；连续两句不重复同一方向，避免机械感。

**手段 B — B-roll / 图标 / 数字特写**：按句表的 `visual_hint` 匹配画面，时间码对齐句子起落。

```python
# 云端素材（关键词搜索，自动下载导入）
project.add_cloud_media("存钱 图标", start_time=t_in, duration="2s", track_name="Broll")
# 本地图片/视频
project.add_media_safe(r"D:\assets\chart.png", start_time=t_in, duration="2s")
```

- 数据/数字→数字特写、图表；概念/术语→图标、关键词卡；场景/案例→B-roll、特写；情绪/观点→人物特写（用手段 A 推近）。
- 无现成素材时用 `add_cloud_media` 搜关键词；不要空着画面不处理。

**手段 C — 段落转场**：段落转折处用缩放脉冲（scale 1.0→1.2→1.0 快速回弹）或 `KP.alpha` 淡入淡出，避免硬切生硬。转场素材可用 `asset_search.py "转场关键词" -c transitions` 查询后应用。

**排版约束**：竖屏 1080×1920 下顶部 ≥250px、底部 ≥400px 安全区；正文行宽 ≤画面 80%；同屏焦点 ≤3；画面切换对齐字幕句边界，不切断句子。

### 阶段 4 — 音效设计与节奏卡点

```python
# 云端音效/音乐（SFX 与 BGM 都走 add_cloud_media）
project.add_cloud_media("转场 whoosh", start_time=t_in, duration="0.5s", track_name="SFX")
bgm = project.add_cloud_media("轻快 科技", start_time="0s", duration="60s", track_name="BGM")
if bgm: bgm.volume = 0.6  # 旁白/人声与 BGM 共存时，BGM 默认 0.6
```

- 卡点位置：句子起落、强调词、画面切换、段落转折；强调音每 3–5s ≤1 次；人声始终最清晰，音效不盖人声。

### 阶段 5 — 校验并保存

1. 三级层级：标题 ≤3、强调每句 ≤3、正文单行 ≤15 字。
2. 声画对齐：字幕/画面/音效时间码一致，无跨句截断；上屏文字与校对后文稿逐字一致（无错字）。
3. 对标适配：若提供 `reference_video`，只迁移形式规则（配色/字号比/节奏/转场），冲突时以当前素材为准，不搬内容。
4. 内容安全：无涉政/涉军/国旗不当/IP 侵权风险。
5. `project.save()` 落盘草稿；报告草稿名、片段数、轨道数、时长。

## 脚本骨架（可复制改造，放项目根目录）

```python
import os, sys

# 1. 探测 skill 根目录
env_root = os.getenv("JY_SKILL_ROOT", "").strip()
skill_root = next((p for p in [
    env_root, os.path.join(os.getcwd(), "skills", "jianying-editor"),
    os.path.join(os.getcwd(), ".agent", "skills", "jianying-editor"),
    os.path.abspath(".agent/skills/jianying-editor"),
] if p and os.path.exists(os.path.join(p, "scripts", "jy_wrapper.py"))), None)
if not skill_root: raise ImportError("找不到 jianying-editor skill 根目录")
sys.path.insert(0, os.path.join(skill_root, "scripts"))
from jy_wrapper import JyProject
from pyJianYingDraft import KeyframeProperty as KP, ClipSettings

# 2. 竖屏项目
project = JyProject("口播精剪_抖音档", width=1080, height=1920)

# 3. 阶段1：粗剪后逐段导入（segments = 校对后的保留区间）
for seg in segments:  # seg = {path, t_in, dur}
    project.add_media_safe(seg["path"], start_time=seg["t_in"], duration=seg["dur"])

# 4. 阶段2/3/4：按句表逐句落字幕、画面、音效（见上文各阶段代码）

# 5. 保存草稿
project.save()
print("DONE: 草稿已保存")
```

执行：`python <项目根目录>/<脚本>.py`。需要导出时：`python <skill_root>/scripts/auto_exporter.py "口播精剪_抖音档" "out.mp4" --res 1080`。

## 默认档（抖音口播）

9:16 / 1080×1920、60s、前 3 秒钩子、正文 ≤15 字、标题 16–20 / 强调 12–14 / 正文 8–10、安全区顶部 250 / 底部 400px、停顿阈值 0.8s、普通句变焦 1.0→1.15、结论句 1.0→1.3、强调音每 3–5s ≤1 次、BGM 0.6。

## 规则约束

**硬约束**：字幕以校对文稿为准（禁识别错字）；画面每句必有变化；三级分层不混轨；每个决策写进脚本注释；对标只迁形式不搬内容；内容安全审查；素材缺失先问；去水词不破坏语义。
**软约束**：标题全片 1–3、强调每句 2–3 词、正文单行 ≤15 字、镜头/变焦 1.5–5s、强调音 3–5s≤1 次。

## 失败与边界

- 检测不到 jianying-editor skill：停止并提示先安装，不臆造 API。
- 文稿与素材对不齐：先用均分时间轴产出草稿，并在报告中标注需人工校准。
- 云端素材不可用：改用本地素材或变焦/花字，不停工。
- 用户要改某处：只改对应片段的脚本行，重存草稿，不整片重跑。
