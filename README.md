# casting-grid-spotlight

将单张人像或萌宠照片制作成 **1080×1920 · 60fps** 抖音爆款**「平行宇宙选角监视墙」**竖屏视频（MP4）的 Agent Skill。

## 效果特点
- **默认 4 图 2×2 巨幅选角监视墙（兼容 5 图 2×3 六宫格）**：先原片全屏扫描开场，再切入 2×2 黑白底片待机监视墙（`CAM 01`–`CAM 04`），每拍冲印点亮并弹升全屏特写，终局 4 格大画幅全景同框对比。
- **单轮一次出齐 4 张不同图**：内置「先一次性输出 4 条独立 Prompt → 并发 `n=1` / Seedream 4 图不同组图 / 2×2 `grid_sheet` 自动切分」三重防呆协议，彻底杜绝单场景重复出 4 张或中途停顿。
- **纯 Pillow + NumPy + FFmpeg（零 OpenCV）**：100% 兼容端内沙箱单命令 `--config-json` 执行与本地 `--manifest` 调试。
- **纯动效音轨（无背景音乐）**：默认 `audio: "sfx-only"`，仅保留双叶片单反快门咔嚓声、弹升/缩回呼啸声与定格音效，方便导入抖音 / 剪映自配热门 BGM。

## 目录结构
- [`SKILL.md`](./SKILL.md) — Agent 完整执行协议、端内沙箱契约与交付门禁
- [`references/prompts.md`](./references/prompts.md) — 时空穿梭物理重打光 / 平行人生 / 萌宠进化 Prompt 模板（含并发单图、4 图不同组图与 2×2 兜底模板）
- [`scripts/render.py`](./scripts/render.py) — 纯 Pillow+NumPy+FFmpeg 1080×1920 60fps 独立渲染脚本
- [`requirements.txt`](./requirements.txt) — Python 依赖（无 OpenCV）

## 快速运行
```bash
# 单命令 inline JSON 模式（端内沙箱推荐，无需临时文件）
python3 scripts/render.py --out path/to/out --config-json '{"base":"base.jpg","steps":[{"label":"01 · 涉谷雨夜","image":"01.jpg"},{"label":"02 · 90s港风","image":"02.jpg"},{"label":"03 · 冰岛极光","image":"03.jpg"},{"label":"04 · 2077赛博","image":"04.jpg"}]}'

# 本地 manifest 文件模式
python3 scripts/render.py --manifest path/to/manifest.json --out path/to/out
```
输出严格隔离：`outputs/final.mp4`（唯一可发布成片，H.264 `yuv420p` + AAC 纯动效音轨）、`work/qa_contact_sheet.jpg` 与 `work/cover.jpg`。
