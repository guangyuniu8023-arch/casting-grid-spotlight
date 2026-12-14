# Casting Grid Spotlight · 平行宇宙选角墙 Prompt 手册（默认 4 图单轮批量出齐）

> **批量出图格式要求**：调用生图模型前，必须先一次性完整输出全部 4 条独立 Prompt（图1~图4），随后单轮批量并发出齐 4 张互不相同的图（**严格 1 条 Prompt = 1 张图，严禁对单个机位生成 4 张重复图**）。

## 1. 推荐 3 套 4 机位选题配方（单轮一次批量出 4 图）

### 选题 A：时空穿梭 · 物理重打光（默认 4 机位：涉谷雨夜 / 90s港风 / 冰岛极光 / 2077赛博）
`原片开场扫描` + 以下 4 格（保持人物姿势、五官、穿搭锁死，仅换世界并同步面部物理重打光；若需 2×3 六宫格可额外补第 5 格 `塞纳河日落`）：
1. `01 · 涉谷雨夜`：bustling rainy Tokyo Shibuya neon crossing at night, colorful glowing Japanese neon signs, wet reflections; physically relight face and hair edges with electric cyan and warm magenta neon rim light
2. `02 · 90s港风`：nostalgic 1990s Hong Kong Mong Kok neon street at night, glowing Cantonese signage bokeh, Wong Kar-wai 35mm film palette; relight with warm tungsten amber and emerald neon glow
3. `03 · 冰岛极光`：ethereal snowy Iceland twilight with dramatic glowing emerald-green and violet Aurora Borealis ribbons and soft falling snowflakes; relight face and hair with cool glacial blue ambient and emerald rim light
4. `04 · 2077赛博`：futuristic Cyberpunk 2077 megacity rooftop skyline, giant glowing holographic sky-billboards, flying vehicle light trails; relight with crisp electric cyan and neon orange reflections
*(可选第 5 格，自动触发 2×3 六宫格：`塞纳河日落` — golden-hour Paris Seine riverbank promenade with Eiffel Tower in warm sunset haze)*

### 选题 B：平行人生电影定妆照（4 机位）
`01 · 民国画报主角` / `02 · 古风侠客` / `03 · 太空宇航员` / `04 · 18世纪油画贵族`

### 选题 C：萌宠叠 Buff 进化史（4 机位）
`01 · 墨镜大佬` / `02 · 宇航员汪/喵` / `03 · 魔法小巫师` / `04 · 身后大爆炸机车老大`

---

## 2. 一次性 4 条独立 Prompt 输出格式（先写齐再批量调用！）

- **并发单图工具（每条严格 `n = 1`）：** 同一轮分别调用 4 次，传入：
  - **Prompt 1（涉谷雨夜，仅出 1 张）**：`严格锁死参考原图中人物的真实五官、表情、发型、服装与头部位置，仅将背景替换为繁华微雨东京涉谷霓虹夜景，对人物面部和发丝边缘施加真实青蓝与洋红霓虹轮廓光重打光，3:4 竖图电影级实拍质感，无文字水印。`
  - **Prompt 2（90s港风，仅出 1 张）**：`严格锁死参考原图中人物的真实五官、表情、发型、服装与头部位置，仅将背景替换为 1990 年代香港旺角霓虹夜景街头与潮湿雾气，施加王家卫 35mm 胶片暖钨丝灯与翠绿霓虹重打光，3:4 竖图，无文字水印。`
  - **Prompt 3（冰岛极光，仅出 1 张）**：`严格锁死参考原图中人物的真实五官、表情、发型、服装与头部位置，仅将背景替换为静谧冰岛雪原极夜、绚丽翠绿紫红极光与飘散细雪，对面部和发丝施加冷调冰蓝与极光绿轮廓重打光，3:4 竖图，无文字水印。`
  - **Prompt 4（2077赛博，仅出 1 张）**：`严格锁死参考原图中人物的真实五官、表情、发型、服装与头部位置，仅将背景替换为未来 2077 摩天大楼高空天台、巨型全息广告与飞行器光轨，施加电光青与橙红全息反射重打光，3:4 竖图，无文字水印。`
- **端内组图工具（若工具单次固定出 4 张组图，如 Seedream 5.0 组图模式）：**
  `基于参考原图生成一组 4 张彼此完全不同的 3:4 竖屏时空穿越定妆照（每张均 100% 锁死原图人物五官、表情、发型与穿搭，仅更换背景并做真实面部重打光，4 张场景绝不重复）：第 1 张背景为东京涉谷霓虹雨夜（青红霓虹轮廓光）；第 2 张背景为 90 年代香港旺角霓虹街头（暖黄翠绿胶片光）；第 3 张背景为冰岛雪原极光与飘雪（冷蓝极光轮廓光）；第 4 张背景为 2077 赛博朋克高空天台夜景（电光青橙全息反光）。严禁输出重复场景，无文字无水印。`

---

## 2. 改图 Prompt 模板（并发调用）

- **时空穿梭 + 物理重打光（选题 A）：**
  `严格锁死参考原图中人物的真实五官、表情、发型、服装与头部居中位置完全不变，仅将人物身后的全部背景环境替换为【{SCENE_AND_RELIGHT}】，对人物面部皮肤、发丝边缘和衣物受光面进行物理级真实重打光，消除一切抠图割裂感，3:4 竖图电影级实拍质感，无文字、无水印。`
- **平行人生定妆照（选题 B）：**
  `以参考原图中的人物作为电影主演，拍摄一张 3:4 竖屏【{ROLE_DESC}】高定电影定妆照。100% 锁死原图人物一眼可认的真实五官长相与自然神态，人物头部保持在画面中上部，呈现院线级摄影光影与服化道，无文字、无水印。`

---

## 3. 可选生视频 Prompt（支持多格同播 I2V）

- `严格从输入图片首帧无缝启动，固定电影机位不切镜。主体保持真实五官稳定，仅做自然微呼吸与轻眨眼，背后时空环境（霓虹车流/极光飘雪/落日微风/星光粒子）细腻流动，呈现电影级活体定妆监视画面。`

---

## 4. 爆款发布文案与评论钩子

- `6 个平行宇宙同框选角🎬 你最想活在几号机位？评论区扣数字 1–6，票数最高的我拿来做头像！#平行宇宙 #AIGC #电影感写真`
