# 量子大合成 · Quantum Merge

![Vanilla JS](https://img.shields.io/badge/Vanilla-JS-f7df1e?logo=javascript&logoColor=black)
![No Dependencies](https://img.shields.io/badge/dependencies-0-22d3ee)
![Canvas 2D](https://img.shields.io/badge/Canvas-2D-a78bfa)
![Single File](https://img.shields.io/badge/single%20file-index.html-818cf8)

> 从一枚光子，坍缩出量子霸权。

<p align="center">
  <img src="screenshot.png" alt="量子大合成开始界面" width="360">
</p>

**在线试玩**：<https://liuk-08.github.io/quantum-merge/>

「量子大合成」（Quantum Merge）是一款量子计算主题的物理合成小游戏（合成大西瓜 / Suika Game 玩法）：把量子粒子投进对撞场，相同的粒子碰撞后坍缩成更高级的组件，从一枚**光子**一路合成到**量子霸权**。

*Quantum Merge is a single-file HTML5 physics merge game: drop quantum particles and collide identical ones to collapse them into higher-tier components, from a photon all the way to quantum supremacy.*

整个游戏只有一个 `index.html`：零依赖、零构建、可离线运行。粒子图标、背景星空和粒子特效由 Canvas 2D 实时绘制，音效由 Web Audio API 实时合成，没有任何图片或音频素材文件。

## 玩法

- 瞄准并投放量子粒子；两个同级粒子接触后坍缩为下一级组件并向上弹起。
- 每次合成得分为 `等级分值 × 连击数`；连续合成会累加连击，1.4 秒内没有新合成则连击归零，链式坍缩可打出高倍率。
- 堆叠越过红色**坍塌线**并持续 1.4 秒即告结束（“波函数已坍塌”）。
- 可投放的粒子为前 4 级：光子、原子、离子、量子比特（随机出现）。
- 每局首次合成到**叠加态**及以上等级时弹出“新组件解锁”提示；最高分保存在浏览器 `localStorage`（键名 `qm_best`）。

### 合成链（14 级）

| 等级 | 组件 | 合成得分 | 半径 (px) |
| :---: | --- | :---: | :---: |
| 1 | 光子 | 1 | 13 |
| 2 | 原子 | 3 | 16 |
| 3 | 离子 | 6 | 20 |
| 4 | 量子比特 | 10 | 24 |
| 5 | 叠加态 | 15 | 29 |
| 6 | 纠缠对 | 21 | 35 |
| 7 | 量子门 | 28 | 41 |
| 8 | 量子线路 | 36 | 48 |
| 9 | 量子芯片 | 45 | 56 |
| 10 | 纠错码 | 55 | 64 |
| 11 | 量子处理器 | 66 | 73 |
| 12 | 量子模块 | 78 | 83 |
| 13 | 量子计算机 | 91 | 93 |
| 14 | 量子霸权 | 105 | 103 |

两个“量子霸权”相撞后不再合成。

## 操作

| 输入方式 | 瞄准 | 投放 |
| --- | --- | --- |
| 鼠标 | 移动 | 点击 |
| 触屏 | 拖动 | 松手 |
| 键盘 | `←` / `→` | `Space` / `Enter` |

## 运行

直接双击打开 `index.html` 即可，无需联网或构建。也可以在本地起一个静态服务器：

```bash
git clone https://github.com/liuk-08/quantum-merge.git
cd quantum-merge
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

在线版本由 GitHub Pages 托管：<https://liuk-08.github.io/quantum-merge/>

## 实现要点

- **单文件、零依赖**：HTML + CSS + 原生 JavaScript 全部内联在 `index.html`（约 30 KB），无框架、无外部资源。
- **自写 2D 物理**：圆与圆刚体碰撞，用冲量法解算（质量 ∝ 半径²）；重力 1900 px/s²，恢复系数 0.09，每帧 3 个子步 × 4 次碰撞迭代，落地速度低于阈值即静止；速度上限 1400 px/s。
- **程序化图标**：14 个等级各有一套 Canvas 路径手绘图标（光子波形、原子轨道、离子、|0⟩、叠加态、纠缠对、H 门、量子线路、Q 芯片、X/Z 稳定子格点、量子处理器、量子模块、量子计算机、量子霸权光环），随球体半径等比缩放。
- **程序化音效**：Web Audio 振荡器合成投放、合成（音高随等级升高）、解锁琶音和失败音效，无音频文件。
- **视觉反馈**：合成粒子爆裂、飘分、连击提示、合成到纠缠对及以上触发屏幕震动、最高级“量子霸权”脉冲光晕、动态星云与闪烁星空背景。
- **分数机制**：连击倍率、平滑滚动计分、最高分本地持久化。
- **移动端适配**：舞台宽度 `min(92vw, 420px)`（逻辑分辨率 420 × 700），支持触控，按设备像素比（最高 2×）渲染。

## 调参

可调参数都在 `index.html` 的 `<script>` 中：

| 位置 | 说明 |
| --- | --- |
| `LEVELS` | 14 级合成链：名称、颜色、图标墨色、分值、半径 |
| `G`、`REST` | 重力加速度、碰撞恢复系数 |
| `DANGER_Y` | 坍塌线高度（默认 150） |
| `W`、`H` | 逻辑画布尺寸（420 × 700） |
| `TOP`、`WALL_L`、`WALL_R`、`FLOOR`、`DROP_Y` | 场地边界与投放高度 |
| `drawIcon(idx, …)` | 各等级图标绘制 |
| `sfxDrop`、`sfxMerge`、`sfxDiscovery`、`sfxOver` | 音效 |

## 目录结构

```
quantum-merge/
├── index.html      # 游戏本体（页面 / 样式 / 物理 / 渲染 / 音效）
├── screenshot.png  # 开始界面截图（供 README 引用）
└── README.md
```

## 技术栈

HTML5 Canvas 2D · 原生 JavaScript (ES6+) · CSS · Web Audio API · localStorage
