# 飞花令 · PetalVerse

一字飞花，满目诗情。

[中文](#中文) | [English](#english)

---

## 中文

飞花令（PetalVerse）是一款免费、开源的古典诗词赏玩工具，收录 **24 个高频令字、318 句经典诗句**，带你重温古人行令雅趣。纯文学、零玄学。

### 特色

- **24 个令字**：花、月、风、雪、春、秋、酒、山、水、云、雨、夜、梦、心、人、天、江、柳、梅、竹、楼、舟、家、愁，一键切换
- **句句有料**：每句诗都配完整全诗、作者、诗名、英文翻译、白话解读
- **一句一图**：点任意一句，可存成一张 1080×1440 的竖排诗句卡——宋体竖排、朱印令字、落款齐备，存下来就能发
- **今日一令**：每天打开，按日期给一个令字、抽一句诗，同一天不重样
- **已读进度**：本地记下你读到第几句，三百多句不必从头翻
- **点击看解读**：点任意一句，弹出全诗与赏析
- **随机抽句、星标收藏**：喜欢的诗句一键收藏，收藏夹里能直接翻回去
- **中英双语、双主题**：羊皮卷亮色 / 暗色蓝，默认亮色
- **纯文学，零占卜**

### 玩法

飞花令是中国古代酒令之一，源出唐代韩翃《寒食》：「春城无处不飞花」。行令者依次说出含指定「令字」的诗句，不可重复，接不上者饮一杯。

### 版本记录

**v1.1.0（2026-12-01）**

- 新增 **诗句卡片导出**：1080×1440 竖版，诗句按句分列、从右往左竖排；短诗一句一列，长诗（如《行路难》96 字）自动改连排，字号随句数从 72px 降到 41px 保证不出框；亮色为宣纸底，暗色为墨蓝底
- 新增 **今日一令**：按当天日期取令字与诗句，同一天固定、跨天轮换
- 新增 **已读进度**：底部显示「已读 N / 318 句 · 收藏 M 句」
- 开屏改为纯代码绘制（原来的 AI 生成海报带水印，且停留 9 秒偏长，现为 2.6 秒）
- 姊妹工具补全至 10 个国风应用

本版实测：`_check_pv.js` 跑完 **22 项全过**（数据完整性、今日一令同日稳定、已读累加、收藏增删、卡片 1080×1440、非空白像素占比 8.9%、暗色底色 14,14,28、96 字最长诗不出框、中英切换、零 404、零运行时报错）。网页本体 114 KB，安卓包 1.52 MB。

### 免责声明

本软件仅供中华古典诗词的学习、赏析与娱乐，不含任何占卜、预测、迷信内容。代码以 MIT 许可发布（见 LICENSE）；所载诗句属公共领域，译文与解读整理自公开文献，版权归作者，转载注明出处。内容仅供参考，可能存在疏漏，欢迎指正。

### 技术说明

单文件 HTML，无后端、无依赖、无追踪，离线可用，浏览器直接打开即用。卡片导出走 Canvas 2D，不联网、不上传图片。在线版：<https://podcatcher962.github.io/PetalVerse/>

---

## English

PetalVerse (Feihua Ling) is a free, open-source classical Chinese poetry companion featuring **24 keywords and 318 classic verses**. Pure literature, no divination.

### Features

- **24 keywords**: flower, moon, wind, snow, spring, autumn, wine, mountain, water, cloud, rain, night, dream, heart, people, sky, river, willow, plum, bamboo, tower, boat, home, sorrow
- **Rich content**: every verse comes with the full poem, author, title, English translation and a plain-language note
- **Verse cards**: turn any poem into a 1080×1440 vertical card — Song-style type set top-to-bottom, a red seal with the keyword, and a signature line. Save it and post it
- **Today's word**: one keyword and one verse a day, chosen by date; stable within a day, different the next
- **Reading progress**: tracks how many of the 318 verses you have opened
- **Tap for details**: tap any verse to reveal the full poem and commentary
- **Random draw & favorites**: save verses you love
- **Bilingual & dual theme**: Chinese/English, parchment-light / dark-blue, light by default
- **Pure literature, zero fortune-telling**

### How to play

Feihua Ling is an ancient Chinese drinking game, named after Han Hong's poem "Spring city, nowhere without flying flowers." Players take turns quoting verses containing the chosen keyword, without repetition.

### Release notes

**v1.1.0 (2026-12-01)** — Verse card export (1080×1440, vertical typesetting, light and dark palettes), Today's word, reading progress, and a code-drawn splash screen replacing the old bitmap. Verified by `_check_pv.js`: 22/22 checks pass, including the 96-character longest poem staying inside the frame.

### Disclaimer

This software is for the study, appreciation and enjoyment of classical Chinese poetry only. It contains no divination, prediction or superstition. Code released under the MIT License (see LICENSE); the poems are public domain, while translations and notes are the author's copyright — credit the source when republishing. Compiled from public sources; may contain errors.

### Technical notes

Single-file HTML with no backend, no dependencies and no tracking. Works offline in any browser. Card export uses Canvas 2D — no network, no upload. Live version: <https://podcatcher962.github.io/PetalVerse/>

---

© 永远的兰兰 · Lanlan Eternal
