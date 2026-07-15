# 松弛手写大字报 · 字幕 & Motion 提示词

> 用途：给竖屏口播视频加字幕 + motion 动画，风格为「松弛手写大字报（奶油底 + 红蓝撞色 + 毛边手写字）」。
> 核心不是精致，是「像设计师随手做出来、但审美很准」。

---

## 英文提示词（Prompt）

Design captions & motion graphics for a vertical (1080×1920) talking-head video in a relaxed hand-drawn big-character-poster style.

**Visual identity:**
- Warm cream paper background (#F7F1DF) — only for stickers / lower-third cards, never covering the footage
- Oversized Chinese brush / handwritten captions, rough torn edges, irregular shapes
- High-saturation tomato red (#EE1E25) × sky blue (#16A7F2) color clash
- Bright yellow (#FFD94D) accents on keywords
- Playful emoji + simple hand-drawn doodle stickers (stars, arrows, waves)
- Asymmetrical, intentionally-misaligned, casual composition
- Handmade, childlike, designer-notebook feeling
- Flat colors only, low-polish, high-saturation but not harsh

---

## 视觉规范（中文速查）

| 元素 | 规范 |
|---|---|
| 视频画面 | 原口播画面，不铺满纸底；纸质感只用于贴纸/卡片 |
| 卡片/贴纸底 | 奶油白纸张 `#F7F1DF` |
| 主强调色 | 番茄红 `#EE1E25` |
| 撞色 | 天蓝 `#16A7F2` |
| 高亮/点缀 | 亮黄 `#FFD94D` |
| 辅助色 | 黑色小字 `#1A1A1A`、浅粉 `#F6A9B5`、草绿 `#65B96A` |
| 字幕字体 | 中文手写/毛笔 —— Google Fonts：`Ma Shan Zheng`（马善政毛笔）、`Zhi Mang Xing`（智芒星）、`Long Cang`（龙藏）、`Liu Jian Mao Cao`（刘建毛草） |
| 关键字 | 超大手写、红/蓝撞色、毛边、轻微旋转歪斜（±3°） |
| 装饰 | emoji + 手绘涂鸦（星星⭐/波浪/箭头👉）、撕纸边 |
| 版式 | 非对称、故意不对齐、留白自然 |
| 反复出现的符号 | 手绘小星 / 爱心贴纸（recurring motif） |

---

## Motion / 结构模板

1. **开场大字报（下三分之一，不遮脸）**：超大红色手写主标题（撕纸/毛边），弹簧弹入 + 轻微歪斜回正；蓝色手写副标题错位叠放。
2. **持续层**：角落手绘贴纸（星星/箭头）轻微 idle 摇摆；一角放小号手写品牌字。
3. **分节转场卡（~0.8–1s）**：整块奶油纸卡翻入，红色手写大字 + emoji，快速翻出。
4. **卡拉OK 字幕**：手写字体，已说→满色、未说→半透明；**关键字「弹出」**放大回弹（红/蓝撞色）+ 轻微旋转，像手写强调，可配一个手绘圈/下划线。
5. **结尾 CTA 贴纸**：奶油纸贴纸「评论区扣『XX』」，黄底红字 + emoji，弹入 + 轻微 wobble 摇摆。

---

## 负面提示词（很重要，别做太精致/太 AI）

不要科技感、不要 3D 渲染、不要渐变光效、不要玻璃拟态、不要赛博朋克、不要真实摄影、不要过度精致、不要商务 PPT 风、不要极简奢侈品风、不要完美规整字体、不要细线条、不要高级灰、不要低饱和冷淡风。

> no futuristic / 3D / glossy gradient / glassmorphism / cyberpunk / over-polished / corporate deck / luxury minimalism / perfectly clean type / thin lines / muted gray.

---

## 核心一句话

**字体要像人写的，颜色要像小孩选的，排版要像设计师故意不对齐的。**
反复强调：`不规则字体、手作感、粗糙边缘、松弛排版、高饱和撞色、设计师笔记感`。

---

## 制作流程（技术）

1. `ffmpeg` 提取音频 → `whisper`(large-v3-turbo / medium, zh) 转写拿时间轴（人工纠正专有名词）。
2. 4K/HEVC 源先转码 1080×1920 H.264（渲染更快、避开 HEVC 解码问题）。
3. Remotion 合成，输出 1080×1920 · 30fps · H.264 + AAC。
4. 字体用 `@remotion/google-fonts/MaShanZheng` 等 `loadFont()` 引入（见 skill `rules/fonts.md`）。

**每个视频独立工程，关键可编辑文件（参考模板）：**
- 配色/字号 → `src/theme.ts`
- 字幕文案 + 时间轴 → `src/transcript.ts`
- 关键字 & 动画类型 → `src/keywords.ts`
- 开场/转场/结尾贴纸 → `src/Overlays.tsx`
- 实时预览：`node_modules/.bin/remotion studio`
