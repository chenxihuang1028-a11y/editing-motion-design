# 小红书插画海报 · 字幕 & Motion 提示词

> 用途：给竖屏口播视频加字幕 + motion 动画，风格为「小红书插画海报（低精度可爱插画 + 手写标题 + 高饱和春日撞色）」。
> 像艺术市集/品牌活动海报，但保持手绘松弛的拙感。

---

## 英文提示词（Prompt）

Design captions & motion graphics for a vertical (1080×1920) talking-head video in a Xiaohongshu illustrated-poster style.

**Visual identity:**
- Playful low-fidelity hand-drawn illustration stickers (cute flat cartoon mascots, slightly rough outlines, sticker-like shapes)
- Soft cream / pastel background (#FFF3D8) only on cards, footage stays visible
- High-saturation but soft spring palette: pink, lake blue, grass green, lemon yellow
- Oversized rounded Chinese handwritten titles, blue × pink alternating
- Text wraps around illustrations with a lively rhythm
- Doodle decorations: flowers, music notes, plants, small tags, dashed lines
- Childlike, market-fair, youthful, commercial-yet-handmade

---

## 视觉规范（中文速查）

| 元素 | 规范 |
|---|---|
| 视频画面 | 原口播画面；插画/贴纸叠加，不铺满 |
| 卡片/贴纸底 | 奶油白 `#FFF3D8` 或浅粉 |
| 主色-粉 | 粉色 `#F79BB7` |
| 主色-蓝 | 湖蓝 `#3BAFE3` |
| 主色-绿 | 草绿 `#65D46E` |
| 高亮/点缀 | 柠檬黄 `#F4E84A` |
| 描边/小字 | 棕色 `#6B4A2F` |
| 字幕字体 | 圆润可爱手写 —— Google Fonts：`ZCOOL KuaiLe`（站酷快乐体）、`Ma Shan Zheng`、`ZCOOL QingKe HuangYou` |
| 关键字 | 蓝/粉交替、圆润加粗，配可爱插画贴纸 |
| 装饰/吉祥物 | 低精度扁平卡通角色、花朵🌸、音符🎵、草丛、手绘涂鸦 |
| 版式 | 文字围绕插画走，边角放日期/logo/小标签 |
| 反复出现的符号 | 一个固定小吉祥物（recurring mascot） |

---

## Motion / 结构模板

1. **开场标题（下三分之一）**：圆润手写大标题（蓝×粉），一个卡通吉祥物从旁边蹦入，弹簧弹跳。
2. **持续层**：角落小吉祥物 + 花朵/音符贴纸缓慢漂浮（idle float）；小号手写品牌标签。
3. **分节转场卡**：柔和色卡滑入 + 插画角色登场，像翻活动海报，0.8–1s。
4. **卡拉OK 字幕**：圆润手写字体，逐字亮起；**关键字「弹出/渐入」**跳一下并弹出对应小插画贴纸（如说到某词蹦出🎵）。
5. **结尾 CTA 卡**：可爱贴纸卡「评论区扣『XX』」+ 吉祥物比心，弹入 + wobble。

---

## 负面提示词

不要科技感、不要 3D 渲染、不要渐变光效、不要玻璃拟态、不要赛博朋克、不要真实摄影、不要过度精致、不要商务 PPT、不要极简奢侈、不要完美规整字体、不要高级灰、不要低饱和冷淡风。

> no futuristic / 3D / glossy gradient / glassmorphism / cyberpunk / over-polished / corporate deck / luxury minimalism / perfectly clean type / muted gray.

---

## 核心一句话

**插画要拙、要可爱，字要像手写招牌，颜色高饱和但柔和。**
反复强调：`低精度插画、手作贴纸感、儿童画感、松弛排版、高饱和撞色`。

---

## 制作流程（技术）

1. `ffmpeg` 提取音频 → `whisper`(large-v3-turbo / medium, zh) 转写拿时间轴（人工纠正）。
2. 4K/HEVC 源转码 1080×1920 H.264。
3. Remotion 合成，输出 1080×1920 · 30fps · H.264 + AAC。
4. 字体 `@remotion/google-fonts/ZCOOLKuaiLe` 等 `loadFont()`；插画贴纸用 SVG/PNG 放 `public/`（见 `rules/images.md`、`rules/fonts.md`）。

**关键可编辑文件（模板）：** `src/theme.ts` 配色 · `src/transcript.ts` 文案时间轴 · `src/keywords.ts` 关键字/贴纸映射 · `src/Overlays.tsx` 吉祥物/转场/CTA · 预览 `remotion studio`。
