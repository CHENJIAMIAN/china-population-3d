# 中国人口分布 3D 交互地图

[简体中文](README.md) · [English](README.en.md)

用 Three.js 从 WorldPop 2020 中国 1 km 人口栅格渲染的三维人口分布图。支持 360° 自由旋转、原生触控缩放/平移、按省查看、城市人口标注与行政区划。

**在线体验：** https://chenjiamian.github.io/china-population-3d/ （[点击打开](https://chenjiamian.github.io/china-population-3d/)）

![中国人口分布 3D 交互地图预览](preview.png)

## 功能

- **360° 自由查看**：Three.js `OrbitControls`，水平方向可无限旋转，极角 0–180°；双击任意地形位置可把旋转中心设到那里。
- **原生鼠标 / 触摸手势**：左键拖动旋转，右键平移，滚轮缩放；触摸为单指旋转、双指捏合缩放、双指拖动平移。
- **精细三维地形**：block5 网格（约 4.6 km 格距），558,853 个顶点、1,108,230 个三角形；带底盖和沿边界生成的垂直裙边，低角度侧视也是封闭的。
- **城市与人口**：默认显示人口前 10 大城市及 2020 年常住人口；放大后依次显示前 20、前 30（过远时自动隐藏，避免拥挤）；每个城市带引线和峰值定位点。
- **行政区划**：省界 + 地级界（贴地显示），可开关；按省查看时只显示该省边界并自动适配视角。
- **按省查看**：右上角下拉选择省级行政区，显示省人口、城市数量及该省全部城市人口标注；支持全国返回。
- **台湾省数据**：补充 WorldPop 2020 台湾 1 km 人口栅格、22 县市边界与人口标注；人口数采用 2020 年底户籍人口 23,561,236 人（内政部户政司）。
- **高度已做视觉压缩**：全图高度标尺 `hscale=1500`（上一版 3000 的一半），避免极值高得离谱；只改显示高度，不改数据排序。

## 数据与口径

- 人口栅格：WorldPop 2020 China 1 km population count（Global_2000_2020_1km）；台湾省用 WorldPop 2020 Taiwan 1 km 栅格补充。
- 行政边界：DataV GeoAtlas（阿里云）省级与地级 GeoJSON；台湾县市界来自 taiwan-atlas（内政部地政司资料）。
- 城市常住人口：2020 年第七次全国人口普查（地级市面板）；台湾省为 2020 年底户籍人口。
- 高度映射：5×5 像素聚合 → 高斯平滑（σ=6 格）→ `t=(S/Smax)^0.58` → 高度 `t×1500`。高度经平滑与幂次压缩，仅作可视化示意，不可用于精确测量。

## 部署

- 纯静态页面：`site/index.html`（数据、Three.js 与 OrbitControls 全部内嵌，离线可打开）。
- 推送到 `main` 后，`.github/workflows/pages.yml` 自动部署到 GitHub Pages；只监听 `site/**` 与 workflow 本身，并设置 `concurrency: cancel-in-progress`。
- 没有构建步骤、没有 npm 依赖，Actions 只做 checkout → upload-pages-artifact → deploy-pages，尽量缩短生效时间。实测一次 `site/index.html` 改动从触发到部署完成约 22 秒（排队约 8 秒 + job 约 10 秒）；GitHub 原生 branch build 约 73 秒，因此采用直传 workflow。
- 本地直接双击 `site/index.html` 也能用。

## 目录

- `site/index.html` — 可部署的最终页面
- `site/favicon.ico` — 站点图标
- `preview.png` — 页面截图
- `.github/workflows/pages.yml` — GitHub Pages 部署流水线

## 许可

页面代码 MIT。WorldPop 数据 CC BY 4.0；DataV 边界与人口数据请遵循各自原始条款。

