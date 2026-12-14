# casting-grid-spotlight

将单张人像或萌宠照片制作成 **1080×1920 · 60fps** 抖音爆款**「2×3 平行宇宙选角监视墙」**竖屏视频（MP4）的 Agent Skill。

## 效果特点
- **默认 4 图 2×2 巨幅选角监视墙（兼容 5 图 2×3 六宫格）**：契合单轮批量生成 4 张不同变体图（1 条 Prompt 出 1 张，绝不重复单场景）。先原片扫描开场，再展开 2×2 黑白底片监视墙（`CAM 01`–`CAM 04`），每拍冲印点亮并弹升全屏特写，终局 4 格高清大画幅全景同框对比。
- **严格批量出图规范**：`SKILL.md` 强制要求 Agent 先一次性列出全部 4 条完整独立 Prompt，再单轮批量并发出齐 4 张不同时空图（绝不对单个机位出 4 张候选图或中途停下）。
- **支持多格同时活体播放 AI 视频**：为任意或全部格子接入 I2V 短视频后，全屏特写与终局 2×3 监视墙可同步驱动多格同时活体循环播放。
- **纯动效交互音轨（无背景音乐）**：默认仅保留双叶片单反机械快门咔嚓声、弹升/缩回转场呼啸声与终局定格音效，方便导入抖音 / 剪映自配热门 BGM。

## 目录结构
- [`SKILL.md`](./SKILL.md) — Agent 完整执行协议与质检门禁
- [`references/prompts.md`](./references/prompts.md) — 时空穿梭物理重打光 / 平行人生定妆照 / 萌宠进化 6 格 Prompt 预设
- [`scripts/render.py`](./scripts/render.py) — 独立 1080×1920 60fps 合成与质检脚本
- [`requirements.txt`](./requirements.txt) — Python 依赖

## 快速运行
```bash
pip install -r requirements.txt
python scripts/render.py --manifest path/to/manifest.json --out path/to/out
```
输出 `output.mp4`（H.264 `yuv420p` + AAC 纯动效音轨）、`qa_contact_sheet.jpg` 与 `cover.jpg`。
