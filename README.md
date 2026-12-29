# 终末地纸墨皮肤 · mcode-endfield-skin

为 [MiniMax Code](https://code.minimax.cn) 桌面端制作的「终末地」风味 UI 皮肤（本地插件）。
纸面与墨色、单一强调色 `#FFFA00` 只做填充、直角细线、等高线底纹与 Saira 宽体拉丁字；不含任何游戏官方素材。

- **主题**：`终末地 · 纸墨`（浅色 + 深色各一套，47 个颜色 token + 9 个代码高亮 token）
- **字体**：`Saira 宽体（含符号备用）`——5 个字重（400/500/600/700/800）的 `Saira Endfield`（WOFF2，每个约 177 KB，合计 0.88 MB）：在 Saira 骨架上合并了 Noto Sans Symbols 2 / Noto Sans Symbols / Noto Sans Math / DejaVu Sans 的备用字形，共 4,471 个码位（箭头、几何符号、制表符、数学符号、媒体控制符号、标点货币、拉丁扩展、希腊/西里尔等）；中文与 Emoji 走扩充后的系统 fallback 链
- **壁纸**：`终末地 · 纸面`、`终末地 · 墨色`（2560×1440）
- **启动页**：`终末地启动页`（长时间等待时会显示按 Esc 跳过的提示，并实时计数已等待秒数）

## 预览

主窗口实测（浅色 + 纸面壁纸 / 深色 + 墨色壁纸）：

| 浅色 · 纸面 | 深色 · 墨色 |
| --- | --- |
| ![浅色主窗口](screenshots/main-light.png) | ![深色主窗口](screenshots/main-dark.png) |

启动页（本地 Chrome 预览）：

| 浅色 · 运行时就绪 72% | 深色 · 就绪 100% |
| --- | --- |
| ![启动页浅色](screenshots/boot-light.png) | ![启动页深色](screenshots/boot-dark.png) |

## 安装

> 需要支持本地插件「外观」能力的 MiniMax Code **桌面端**。插件外观只在本机桌面生效，SSH / 云端会话不会生效；纯外观插件会被过旧版本拒绝安装。

### 方式 A：下载 Release ZIP（推荐）

1. 到 [Releases](../../releases) 下载 `endfield-skin-1.2.0.zip`
2. 解压到 MiniMax Code 数据目录的 `plugins/` 下（默认 `~/.minimax/plugins/`，Windows 为 `C:\Users\<用户名>\.minimax\plugins\`）
3. 确认最终路径为 `~/.minimax/plugins/endfield-skin/.minimax-plugin/plugin.json`
4. 等待客户端自动扫描（或重启），在 **设置 → 插件 → 本地插件** 中看到「终末地 UI 皮肤」

### 方式 B：直接 clone 仓库

```bash
git clone https://github.com/RoderickEzreal/mcode-endfield-skin.git ~/.minimax/plugins/endfield-skin
```

> 仓库根目录就是插件包根目录（`.minimax-plugin/plugin.json` 在根下）；`README.md`、`LICENSE`、`screenshots/` 是文档文件，不影响插件扫描。

## 启用

安装插件不会自动替换外观，需要你在插件详情页里手动选择（不会修改你的系统主题）：

- 国内版链接：`minimax-cn://plugin/details?name=endfield-skin`
- 国际版把 scheme 换成 `minimax://`
- 或：**设置 → 插件 → 本地插件 → 终末地 UI 皮肤**

在面板里：

1. **主题「终末地 · 纸墨」→ 应用**。明暗模式继续跟随你自己的「浅色 / 深色 / 跟随系统」；Saira 随主题生效，也可在字体区单独设为 UI / 代码字体。**从 v1.0.0 升级到 v1.1.0 后，请在插件面板里重新点一次「应用」或重启客户端**，让新版字体家族（`Saira Endfield`）生效。
2. **壁纸**：同一时间只有一张生效。
   - 浅色推荐「终末地 · 纸面」→ **用作壁纸**
   - 深色推荐「终末地 · 墨色」→ **用作壁纸**
   - 默认 模糊 0px / 压暗 0% / 正文背景不透明度 72%，可在下方滑块微调。
3. **启动页「终末地启动页」→ 打开「用作开机画面」**（同一时间只能有一个插件使用开机画面）。

## 设计

- **变体**：standard（`yellow #FFFA00` / neutral 纸色 / 0 圆角 / contours 等高线 / standard / full）
- **主视觉**：启动页超大宽体 `MINIMAX / CODE` 实心 + 空心字标，配真实启动进度、阶段、日期时间与当前深浅模式
- **页面类型**：启动页 = 展示页

配色关键值：

| 角色 | 浅色 | 深色 |
| --- | --- | --- |
| 纸（`bg_default_primary`） | `#F4F4F2` | `#191919` |
| 板（`bg_default_primary_elevated`） | `#FFFFFF` | `#222222` |
| 墨（`text_default_primary`） | `#161616` | `#EDEDED` |
| 次墨（`text_default_secondary`） | `#5C5C5C` | `#A3A3A3` |
| 强调色（填充） | `#FFFA00` | `#FFFA00` |
| 链接 / 强调文字（`text_default_accent`） | `#161616`（浅色里黄不能当字） | `#FFFA00` |
| 状态块（`bg_status_blue`） | `#FFF7B0` | `#38330F` |

规则：
- 浅色主题里黄色只做填充，绝不作为文字或线条（`text_default_accent` / `border_accent` / 图标在浅色里用墨）；
- 深色主题里黄色是「当前位置 / 可点击 / 提醒」的线条与文字；
- 红色不出现在任何主题值里（只保留宿主的删除语义）；
- `recipe.elevation = flat`，`controlRadius / surfaceRadius / composerRadius / messageRadius = 0`。

## 目录结构

```text
.
├── .minimax-plugin/plugin.json        # 本地插件清单（name: endfield-skin）
├── appearance/appearance.json         # 主题 / 字体 / 壁纸 / 页面声明
├── fonts/
│   ├── SairaEndfield-Regular.woff2    # 400（含备用符号字形，约 177 KB）
│   ├── SairaEndfield-Medium.woff2     # 500
│   ├── SairaEndfield-SemiBold.woff2   # 600
│   ├── SairaEndfield-Bold.woff2       # 700
│   ├── SairaEndfield-ExtraBold.woff2  # 800
│   ├── Saira-OFL.txt                  # Saira: SIL OFL 1.1
│   ├── Noto-OFL.txt                   # Noto Sans Symbols 2 / Symbols / Math: SIL OFL 1.1
│   └── DejaVu-LICENSE.txt             # DejaVu Sans: Bitstream Vera / DejaVu 许可
├── wallpapers/
│   ├── endfield-paper.webp            # 2560×1440 浅色壁纸（配纸面，无损 WebP）
│   └── endfield-ink.webp              # 2560×1440 深色壁纸（配墨色，无损 WebP）
├── pages/boot/                        # 启动页（静态页，沙箱内运行、无网络）
│   ├── index.html
│   ├── endfield.css
│   ├── contours/contour-a.svg, contour-b.svg
│   └── fonts/                         # boot-saira.woff2（Saira 可变字体 ASCII 子集）+ Saira-OFL.txt
├── icon.png / icon-dark.png           # 插件明暗图标
├── screenshots/                       # 文档截图
├── README.md
└── LICENSE                            # MIT
```

## 自定义

- 颜色都在 `appearance/appearance.json` 的 `themes[0].modes.{light,dark}.colors`（名字必须是 MiniMax Code 的主题 token，未知名字会令整条主题被丢弃）。改完保存，等自动扫描（或重新打开插件设置）即可。
- 壁纸 / 启动页替换：替换 `wallpapers/` 下同名文件，或改 `appearance/appearance.json` 的 `wallpapers[]` 后同步改文件名。
- 启动页文案、布局、动效在 `pages/boot/index.html`；启动页通过 `window.mcodeAppearance` 读取真实进度与外观模式，不能联网。

## 已知边界

- 主题数据只能控制配色、代码配色、背景氛围、圆角、阴影档位与字体；宿主自绘的部分表面（如右侧「进度」面板、弹窗）仍保留宿主自己的圆角。
- 安装 / 启用只作用于当前 MiniMax Code 桌面客户端；不写入或修改宿主设置文件，外观需你在插件面板里手动点击应用。
- 启动页只在下次启动客户端时出现；按 `Esc` 可跳过，就绪后 30 秒宿主会强制继续。
- 启动页已适配「减少动态效果」（`prefers-reduced-motion` 与 `getAppearance().reducedMotion`）。
- **启动页长时间停在「RUNTIME READY / 运行时就绪 55%」时：按一下 `Esc` 即可跳过启动页、直接进入主界面。** 这是宿主（MiniMax Code）的启动页协议在极少数情况下没收到主窗口渲染进程的「首帧就绪」信号所致（日志里可见 `[PluginBoot] progress stage=runtime-ready` 之后不再出现 `interface-rendered`，直到按 Esc 记录 `escape-before-ready`）。v1.1.1 起，等待超过 12 秒启动页会显示醒目提示并实时计数已等待秒数；若不希望再遇到，可在插件设置里关闭「用作开机画面」。
- 中文与 Emoji 没有并入字体文件（体积原因），由 fallback 链使用系统字体：`Microsoft YaHei UI / Microsoft YaHei / PingFang SC / Hiragino Sans GB / Noto Sans CJK SC / Noto Sans SC / Source Han Sans SC / WenQuanYi Micro Hei / Segoe UI Symbol / Apple Symbols / Segoe UI Emoji / Apple Color Emoji / Noto Color Emoji / Segoe UI / Arial`。本机 Windows 已实测中文与 Emoji 正常。
- 备用字形合并时按**实用块**精简过（v1.2.0）：只保留基础拉丁/IPA/修饰符/组合符、希腊语、西里尔语、拉丁扩展附加、U+2000–U+2BFF 标点与符号块（含箭头、数学运算符、制表符、几何图形、装饰符号、杂项符号、盲文、增补箭头等）、CJK 标点（U+3000–303F）与半角/全角形式（U+FF00–FFEF）。未并入：Plane 1（数学字母数字、各类象形符号）、希腊扩展、希伯来/阿拉伯/叙利亚/亚美尼亚/格鲁吉亚/加拿大音节文字、印度与东南亚诸文字、注音扩展、谚文/假名/CJK 统一表意（由系统 CJK 字体负责）、字母表现形（连字等）。缺字时会自动落到系统字体（Segoe UI / Segoe UI Emoji / 微软雅黑等）。
- 符号备用字形合并进每个字重时使用的是各符号字体的 Regular 轮廓，因此在粗体文本里的符号/制表符不会随字重变粗。

## 更新日志

### v1.2.0

性能优化（实测数据见仓库 `OPTIMIZATION_REPORT.md`）：

- 主题字体改为 WOFF2 并按实用块精简：5 个字重 7.53 MB → 0.88 MB（−88%），码位保持 4,471 个常用块；冷启动字体加载实测约 170 ms → 约 140 ms。
- 启动页字体由 484 KB 的 Saira 可变字体子集化为 `boot-saira.woff2`（96 码位，78 KB）；启动页用到的 `endfield.css` 从 56 KB 裁剪为 11 KB；等高线 SVG 坐标取整；启动页资源总量 697 KB → 213 KB（−69%）。
- 两张壁纸改为无损 WebP（像素级一致）：468 KB → 190 KB。
- UI 字体 fallback 链补充 `Segoe UI`、`Arial`（共 16 项，到上限）。
- 整个插件包：8.66 MiB → 1.60 MiB（−82%）。

### v1.1.1

- 启动页增加长时间等待提示：等待超过 12 秒仍未收到主界面就绪信号时，显示「按 Esc 跳过启动页，直接进入主界面」提示条；页脚实时显示「已等待 N 秒」。
- 启动页移除未使用的 1.5 MB 符号备用字体（`EndfieldSymbols.ttf` 及其许可证副本），启动页字体只保留 Saira 可变字体，加载更轻。
- 启动页字段分隔符由 `│` 改为 `/`（Saira 本身不含制表符字形，避免依赖系统字体）。
- 定位到「启动页停在运行时就绪 55%」的触发条件：宿主未收到主窗口首帧就绪信号时，仅 `Esc` 能结束启动页；文档补充了说明与临时规避方式（关闭「用作开机画面」）。

### v1.1.0

- 修复：部分字符和符号没有被 Saira 覆盖（箭头、几何图形、制表符、数学符号、媒体控制键、`⎋` 等特殊符号）。
- 将 Noto Sans Symbols 2、Noto Sans Symbols、Noto Sans Math、DejaVu Sans 的缺失字形合并进 `Saira Endfield` 5 个字重（400–800），码位覆盖从 661 增至 9,676。
- 扩展 UI 字体与代码字体的 fallback 链（CJK / 符号 / Emoji 共 14 项）。
- 启动页新增 `EndfieldSymbols.ttf` 符号备用字体，并保留 Saira 可变字体以维持宽体字标。

### v1.0.0

- 首次发布：主题「终末地 · 纸墨」（浅色 / 深色）、Saira 宽体字体、纸面 / 墨色壁纸（2560×1440）、终末地启动页。

## 致谢与许可

- 设计规则、网页套件组件（`ef-*` 类、`endfield.css`）与等高线 SVG 来自 [endfield-ui skill](https://github.com/hhikr/endfield-ui-skill)（该 skill 声明其代码、模板、token 与规则可自由使用）。
- Saira 字体：Copyright 2020 The Saira Project Authors，SIL Open Font License 1.1（见 `fonts/Saira-OFL.txt`）。
- 备用符号字形：Noto Sans Symbols 2 / Noto Sans Symbols / Noto Sans Math，Copyright The Noto Project Authors，SIL Open Font License 1.1（见 `fonts/Noto-OFL.txt`）；DejaVu Sans，Bitstream Vera / DejaVu 许可（见 `fonts/DejaVu-LICENSE.txt`）。
- 本仓库原创部分（主题配色映射、启动页、壁纸、文档）：**MIT**，见 [LICENSE](LICENSE)。
- 仅借鉴工业纸墨风格的**结构与规则**，未使用任何游戏官方字体、标志、图标、立绘、截图或文案；与 Hypergryph / 鹰角网络及其关联公司无关。
