# 美式复古撞色排版 · 字幕 & Motion 提示词

> 用途：给竖屏口播视频加字幕 + motion 动画，风格为「美式复古撞色排版（70s 广告牌 + 粗衬线大学风 + 深紫湖蓝奶油黄撞色）」。
> 像复古美国食品包装 / 大学海报，干净但有复古质感。

---

## 英文提示词（Prompt）

Design captions & motion graphics for a vertical (1080×1920) talking-head video in an American vintage color-block style.

**Visual identity:**
- Large rounded-rectangle color blocks dividing the layout (deep purple top / teal bottom)
- Deep purple × teal blue × warm cream yellow — strong retro color contrast
- Arched English text in bold retro slab-serif "college" font
- Oversized bold Chinese title typography, tight spacing, old advertising-sign feeling
- Decorative badges, circular text seals, pill-shaped buttons
- 1970s American retro advertising / vintage packaging aesthetic — flat, clean, nostalgic

---

## 视觉规范（中文速查）

| 元素 | 规范 |
|---|---|
| 视频画面 | 原口播画面；圆角色块卡片/字幕条叠加 |
| 卡片底-上 | 深紫 `#22005A` |
| 卡片底-下 | 湖蓝 `#0FA6B8` |
| 主字色 | 奶油黄 `#F8E6B4` / 米白 `#FFF4D4` |
| 撞色-暖 | 橙红 `#E95E3E` |
| 撞色-绿 | 草绿 `#3F9C5A` |
| 字幕字体（中） | 复古粗标题 —— Google Fonts：`ZCOOL QingKe HuangYou`、`Noto Serif SC`(Black) |
| 字幕字体（英） | 粗衬线大学风 —— Google Fonts：`Alfa Slab One`、`Bevan`、`Ultra`（拱形排版） |
| 关键字 | 奶油黄/橙红填充，圆角胶囊或徽章包裹弹出 |
| 装饰 | 圆形文字环徽章、胶囊按钮、拱形英文、四角小标签 |
| 版式 | 圆角矩形大色块上下分区，文字居中超大 |
| 反复出现的符号 | 圆形徽章/印章（recurring seal） |

---

## Motion / 结构模板

1. **开场标题卡（下三分之一）**：圆角色块卡滑入（紫/蓝分区），拱形英文 slab-serif 描出 + 奶油黄中文大标题弹入。
2. **持续层**：一角圆形文字环徽章缓慢旋转常驻；顶部小胶囊标签。
3. **分节转场卡（~1.1s）**：整屏圆角色块推入（紫上蓝下），拱形英文 + 中文大字 + 徽章弹跳。
4. **卡拉OK 字幕**：复古粗字逐字亮起；**关键字**用奶油黄/橙红胶囊或徽章包裹弹出（scale 回弹）。
5. **结尾 CTA 卡**：圆角色块卡 + 胶囊按钮「评论区扣『XX』」+ 旋转印章，弹入。

---

## 负面提示词

不要科技感、不要 3D 渲染、不要渐变光效、不要玻璃拟态、不要赛博朋克、不要真实摄影、不要过度精致、不要商务 PPT、不要极简奢侈、不要细线条、不要高级灰、不要低饱和冷淡风。

> no futuristic / 3D / glossy gradient / glassmorphism / cyberpunk / over-polished / corporate deck / luxury minimalism / thin lines / muted gray.

---

## 核心一句话

**色块要大要圆角、配色要撞（紫/蓝/奶油黄）、字要复古粗衬线，像老广告牌。**
反复强调：`美式复古、粗衬线大学风、圆角大色块、强对比撞色、徽章印章、广告排版`。

---

## 制作流程（技术）

1. `ffmpeg` 提取音频 → `whisper`(large-v3-turbo / medium, zh) 转写拿时间轴（人工纠正）。
2. 4K/HEVC 源转码 1080×1920 H.264。
3. Remotion 合成，输出 1080×1920 · 30fps · H.264 + AAC。
4. 字体 `@remotion/google-fonts/AlfaSlabOne`、`ZCOOLQingKeHuangYou` 等 `loadFont()`（见 `rules/fonts.md`）；拱形文字可用 SVG `textPath`。

**关键可编辑文件（模板）：** `src/theme.ts` 配色 · `src/transcript.ts` 文案时间轴 · `src/keywords.ts` 关键字/胶囊徽章效果 · `src/Overlays.tsx` 色块转场/徽章/CTA · 预览 `remotion studio`。
