# 赛博粗野主义 · 字幕 & Motion 提示词

> 用途：给竖屏口播视频加字幕 + motion 动画，风格为「未来感 pitch deck / 赛博粗野主义（Cyber Brutalism）」。

---

## 英文提示词（Prompt）

Design a futuristic pitch deck in a cyber brutalism style.

**Visual identity:**
- Black background (#0A0A0A)
- Neon lime green (#B8FF2C) as the primary accent
- White typography
- Thin grid system covering the entire canvas
- Swiss design layout with large empty spaces
- Bold geometric sans-serif typography
- Experimental oversized titles
- Minimal illustrations
- Rounded smiley face icon as a recurring visual element
- Thin outline boxes and borders
- Clean vector graphics only
- High contrast
- Modern startup presentation aesthetic

---

## 视觉规范（中文速查）

| 元素 | 规范 |
|---|---|
| 背景 | 纯黑 `#0A0A0A` |
| 主强调色 | 霓虹柠檬绿 `#B8FF2C` |
| 文字 | 白色为主，强调词用柠檬绿 |
| 网格 | **默认不铺网格**（会挡画面/挡脸）；只在**无人纯 b-roll 画面**（展示电脑/截图/产品时）短暂铺满全屏细网格，人物一回画面就淡出 |
| 版式 | 瑞士设计（Swiss）、大量留白、非对称 |
| 标题字体 | 粗体几何无衬线 / 实验性超大号 |
| 数字 | 空心描边超大号（如 01–05） |
| 插画 | 极简、纯矢量、高对比 |
| 反复出现的符号 | 圆角笑脸 icon（recurring motif） |
| 边框 | 细线描边盒子 / 四角括号 HUD |

---

## Motion / 结构模板

1. **开场标题（画面上方 或 下三分之一，务必不遮脸）**：超大双语标题 + 笑脸 + 副标签（如 `5 SOURCES · 中英都有`），弹簧滑入/滑出。人物脸占中间时优先放**顶部越过人物**。
2. **HUD 持续层**：四角括号（开场绘制动画）、顶部状态栏 `名称 0X/05`、底部进度条 + 笑脸 + 品牌字。
3. **分节转场卡（全屏接管 ~1.1s）**：空心描边大号数字 + 名称 + 柠檬绿下划线 + 中文副标题，弹簧 + 滑入。
4. **卡拉OK 字幕**：细描边框，绿光高亮随语音逐字扫过（白 → 柠檬绿）。
5. **结尾 CTA 卡（全屏）**：大笑脸 + `YOUR TURN` + 问句 + `COMMENT ↓`。

---

## 制作流程（技术）

1. `ffmpeg` 提取音频 → `whisper`(medium, zh) 转写，拿到精确时间轴。
2. 用原文案 + whisper 时间轴对齐，生成字幕（人工纠正专有名词）。
3. 4K 源转码为 1080×1920 H.264（渲染更快、避开 HEVC 解码问题）。
4. Remotion（React）合成叠加层并渲染，输出 1080×1920 · 30fps · H.264 + AAC。

**Remotion 工程路径**：`/Users/michaelliu/Documents/claude-workspace/remotion-demo`（Composition：`CyberPitch`）
- 配色/字号：`src/CyberPitch/theme.ts`
- 网格浓度/遮罩：`src/CyberPitch/Grid.tsx`
- 字幕文案：`src/CyberPitch/captionsData.ts`
- 分节名称/时长：`src/CyberPitch/index.tsx`（`SECTIONS` / `CARD_FRAMES`）
- 实时预览：`cd remotion-demo && npm start` → 选 `CyberPitch`
