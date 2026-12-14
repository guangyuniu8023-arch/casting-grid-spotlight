# casting-grid-spotlight

将单张人像或萌宠照片制作成 **1080×1920 · 60fps** 抖音爆款**「2×3 平行宇宙选角监视墙」**竖屏视频（MP4）的 Agent Skill。

## 效果特点
- **2×3 导演选角监视墙（`CAM 01`–`CAM 06`）**：原片彩色在线，其余 5 个平行宇宙初始呈暗调黑白扫描线底片待机；每拍逐格冲印点亮并平滑弹升至全屏特写（带金色导演取景框与场记板），最后优雅缩回网格呈现 6 格全景同框对比。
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
