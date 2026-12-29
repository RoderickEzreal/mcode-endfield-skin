# 终末地纸墨皮肤插件 性能优化报告（v1.1.1 → v1.2.0）

- 日期：2026-12-29
- 对象：`C:\Users\ROG\.minimax\plugins\endfield-skin`（GitHub：`RoderickEzreal/mcode-endfield-skin`）
- 备份：`_backup/endfield-skin_v1.1.1_pre-perf_20261229/`（完整递归副本，20 文件 8.66 MiB）与 `_backup/mcode-endfield-skin_v1.1.1_pre-perf_20261229/`
- 环境：Windows 10.0.26300，Chrome 无头模式（`--headless=new`，CDP 实测），Python 3.9 + fontTools 4.60.2 + brotli + Pillow 11.3

## 1. 结论速览

| 指标 | v1.1.1（基线） | v1.2.0（优化后） | 变化 |
|---|---:|---:|---:|
| 插件包总体积 | 9,082,857 B（8.66 MiB） | 1,673,467 B（1.60 MiB） | **−81.6%** |
| 主题字体 5 字重合计 | 7,531,620 B（TTF） | 884,460 B（WOFF2） | **−88.3%** |
| 单字重字体 | 1.51 MB | 177 KB | −88.3% |
| 字体码位（每字重） | 9,676 | 4,471（保留实用块） | −53.8% |
| 应用启动字体冷加载（5 个 FontFace） | 中位 168 ms | 中位 141 ms | **−16%** |
| 启动页资源总量（5 个请求） | 696,739 B | 212,565 B | **−69.5%** |
| 　启动页字体 | 483,700 B（Saira 可变字体） | 78,336 B（boot-saira.woff2） | −83.8% |
| 　启动页 CSS | 56,115 B（整套 UI kit） | 10,822 B（只留用到的规则） | −80.7% |
| 　等高线 SVG ×2 | 144,053 B | 110,532 B | −23.3% |
| 壁纸 ×2 | 468,290 B（PNG） | 190,180 B（无损 WebP，像素一致） | −59.4% |
| 启动页目录体积 | 684.7 KiB | 211.9 KiB | −69.1% |

## 2. 基线：开销在哪里

1. **主题字体是绝对大头**：v1.1.0 为解决缺字符号，把 Noto Sans Symbols 2 / Noto Sans Symbols / Noto Sans Math / DejaVu Sans 的约 9,000 个备用字形合并进 Saira 的 5 个静态字重（400/500/600/700/800），每个 TTF 1.5 MB，合计 7.53 MB，占插件包 83%。
   - MiniMax Code 宿主对「已应用的插件字体」会为每个文件创建 `FontFace` 并 `Promise.all(face.loaded)`，在就绪前给 `<html>` 加 `mavis-plugin-font-pending` 类隐藏 `body`（上限 2000 ms，见 app 内联脚本），所以这 5 个文件的下载/解码时间直接落在启动关键路径上。
   - 实测（Chrome 无头，冷启动新实例，5 个 FontFace 全部 load）：**基线 TTF 168–171 ms**。
   - 顺带测了「不裁剪、只转 WOFF2」：2.76 MB，但冷启动 **244–256 ms**（Brotli 解码成本大于省下的本地 IO），说明本地加载场景不能只看体积，必须配合裁剪。
2. **启动页**每次开机加载 5 个文件、697 KB：整份 `endfield.css`（56 KB，实际只用到 11 个 `ef-` 类）、两张等高线 SVG（144 KB）、整份 Saira 可变字体（484 KB，页面只用到 ASCII 字符）。
3. **壁纸**：2560×1440 PNG 合计 468 KB（无损 WebP 可减到 190 KB 且像素一致）。
4. 其他（icon、README、appearance.json）占比小，未动。

## 3. 做了什么

### 3.1 主题字体：实用块裁剪 + WOFF2（`fonts/SairaEndfield-*.woff2`）
- 从 v1.1.1 的 5 个 TTF 逐字重子集化（`fontTools.subset`，保留全部 OpenType 布局特性 GSUB/GPOS/GDEF、全部 name），再转 WOFF2（无损压缩）。字体家族名 `Saira Endfield`、字重 400–800 不变。
- **保留**的 Unicode 块（每字重 4,471 码位）：基础拉丁、IPA/修饰符/组合符（U+0000–052F）、希腊语、西里尔语、拉丁扩展附加（U+1E00–1EFF）、U+2000–2BFF（一般标点、货币、字母式符号、数字形式、箭头、数学运算符、杂项技术（⌘⌥⏺⌫ 等）、制表符、几何图形、杂项符号、装饰符号、增补箭头、盲文等）、CJK 标点（U+3000–303F）、半角/全角形式（U+FF00–FFEF）。
- **未并入**（缺字改走系统 fallback）：Plane 1（数学字母数字、各类象形符号）、希腊扩展、希伯来/阿拉伯/叙利亚/亚美尼亚/格鲁吉亚/加拿大音节文字、印度与东南亚文字、注音扩展、假名/谚文/CJK 表意（本就由系统 CJK 字体负责）、字母表现形（连字等）。
- fallback 链补了 `Segoe UI`、`Arial`（共 16 项，已到协议上限），Windows 上被裁掉的希腊/西里尔/阿拉伯/希伯来等可落到 Segoe UI，emoji 落到 Segoe Emoji。
- 覆盖自检：arrows / shapes / box / math / greek / cyrillic / latin-ext / circled / roman / fractions / currency / punct 共 16 组 580+ 符号与基线一致（仅 `₿` 基线本身就没有）；与基线对比删掉 5,205 个码位。

| 文件 | v1.1.1 | v1.2.0 |
|---|---:|---:|
| SairaEndfield-Regular | 1,506,420 B | 176,812 B |
| SairaEndfield-Medium | 1,506,420 B | 177,028 B |
| SairaEndfield-SemiBold | 1,506,300 B | 177,016 B |
| SairaEndfield-Bold | 1,506,188 B | 176,756 B |
| SairaEndfield-ExtraBold | 1,506,292 B | 176,848 B |

冷加载复测（3 次全新浏览器实例，5 个 FontFace 各自独立 URL）：**149 / 94 / 141 ms（中位 141 ms）**，基线 168 / 171 / 168 ms（中位 168 ms）。`FontFace(family, 'url(...)')` 不带 format 提示也能被 Chromium 正确识别（页面实测字体状态 loaded、文字按 5 个字重正确渲染）。

### 3.2 启动页资源
- `pages/boot/fonts/Saira.ttf`（483,700 B，661 码位）→ `boot-saira.woff2`（78,336 B，96 码位 = ASCII 0x20–0x7E + `—`）：子集化可变字体，保留 `wght 100–900` 与 `wdth 50–125` 两个轴，宽体字标/字重全部不变；`index.html` 的 `@font-face` 改为引用新文件与 `format("woff2")`。
- `pages/boot/endfield.css` 56,115 → 10,822 B：按启动页实际用到的 11 个 `ef-` 类（`ef-tri/ef-field/ef-eyebrow/ef-wordmark/ef-progress/ef-notice/ef-contours/ef-in-*` 等）和基础规则裁剪，保留 `:root` 设计 token、暗色模式、`@media (prefers-reduced-motion)`、`@keyframes ef-drive/ef-come/ef-sweep` 等必要片段。
- 等高线 SVG 坐标由一位小数四舍五入为整数（显示尺寸约 1.8× 放大，误差 ≤0.9px，9% 透明度细线）：73,924 → 56,845 B、70,129 → 53,687 B。
- 结果：启动页 5 个请求 696,739 → 212,565 B（CDP 实测 212,677 B，含协议开销）；启动页目录 684.7 → 211.9 KiB。

### 3.3 壁纸：PNG → 无损 WebP
- `endfield-paper.png` 249,212 → `endfield-paper.webp` 100,854 B；`endfield-ink.png` 219,078 → `endfield-ink.webp` 89,326 B（`lossless=True, method=6`，逐像素比对 `tobytes()` 完全一致）；`appearance.json` 的 `image` 路径同步改 `.webp`（宿主的壁纸扩展名白名单支持 webp）。

### 3.4 其他
- `appearance.json`：字体文件路径改 `.woff2`，fallback 16 项，其余（47 色 token、代码配色、recipe、壁纸默认值、页面声明）保持不变。
- `plugin.json`：版本 1.2.0，描述更新。
- README / NOTICE 更新（字体清单、裁剪说明、v1.2.0 更新日志）。

## 4. 验证

| 项目 | 结果 |
|---|---|
| 包结构 / JSON / manifest / 外观声明（token 名、色值、ID、路径、扩展名、fallback≤16、壁纸尺寸、页面目录） | ALL CHECKS PASSED（`validate_v120.py`） |
| 字体覆盖（16 组常用符号 + 拉丁扩展/希腊/西里尔） | 与基线一致，无新增缺失 |
| WOFF2 元数据 | `usWeightClass` 400/500/600/700/800 正确，family `Saira Endfield`，`flavor=woff2` |
| 字体加载（Chrome FontFace，冷启动） | 中位 168 → 141 ms；`document.fonts` 状态 loaded |
| 启动页视觉回归（真实等待 2.5 s CDP 截图 vs 基线，1440×900） | 卡住场景差 339 px、就绪场景差 165 px（>阈值 24/765；全屏 1,296,000 像素），最大差异在右上时钟秒数（382）；其余 ≤45 为等高线取整/字形抗锯齿的亚像素差 |
| 壁纸像素 | 与 PNG 逐像素一致 |
| 启动页安装后实渲染 | 无头 Chrome 渲染正常（`Saira Variable: loaded`，字标/进度/中文/提示条正常） |

## 5. 未做 / 已知取舍

- **未删字重**（保持 400–800 五个字重，避免粗体被合成粗体替代）。
- **未裁 CJK/Emoji**：本来就不在字体里，走系统 fallback。
- **未改主题色、tokens、启动页逻辑**，不涉及视觉设计变化。
- 被裁掉的冷门文字块依赖系统字体：本机 Windows 上由 Segoe UI / Segoe UI Symbol / Segoe UI Emoji / 微软雅黑等承载；若某个极冷门字符（如数学字母数字 𝔸、象形符号 🖥）在无对应系统字体的环境显示为豆腐块，属于此次裁剪的已知边界。
- 冷启动字体加载的快慢受磁盘缓存影响较大（多次测量 94–149 ms 有波动），中位数较基线明显更快，但非严格恒定。
- 本机 MiniMax Code 正在运行中，新字体需在下次重启客户端或重新应用主题后生效；未在真实客户端重启验证。

## 6. 产物位置

- 已安装插件：`C:\Users\ROG\.minimax\plugins\endfield-skin`（v1.2.0）
- 仓库副本：`D:\Minimax\MiniMax Workspace\mcode-endfield-skin`（同步后推送 GitHub，Release v1.2.0）
- 优化前备份：`D:\Minimax\MiniMax Workspace\_backup\endfield-skin_v1.1.1_pre-perf_20261229\`
- 测试脚本与中间产物：`D:\Minimax\MiniMax Workspace\_tmp\perf\`（build_optimized.py、build_boot_css.py、cdp_measure.mjs、validate_v120.py 等）
