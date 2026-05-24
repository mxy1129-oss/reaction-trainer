# 反应速度训练 · Reaction Trainer

### 🎮 [点这里立刻试玩 →](https://mxy1129-oss.github.io/reaction-trainer/)

一个用来锻炼反应速度的浏览器小游戏。零依赖，单文件 HTML，打开即玩。

![Play](https://img.shields.io/badge/Play-online-22c55e?style=for-the-badge&logo=github)
&nbsp;
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

## 三个关卡

| 关卡 | 名称 | 描述 | 反应窗口 |
| --- | --- | --- | --- |
| **Level 1** | 入门 Classic | 经典模式，等待 1.0–3.5 秒，屏幕变绿瞬间点击 | 2000 ms |
| **Level 2** | 进阶 Quick | 等待间隔缩短到 0.5–2.0 秒，反应窗口收紧 | 800 ms |
| **Level 3** | 大师 Mixed Signal | 等待期红色、黄色交替闪烁干扰，只能在 **绿色** 时点击 | 800 ms |

每关 5 轮，取平均反应时间，每关的历史最佳独立保存在浏览器 localStorage。

## 玩法

1. 选择关卡
2. 点击屏幕开始
3. 等待屏幕变绿（中途出现红/黄不要点）
4. 屏幕变 **绿色** 瞬间立刻点击（或按空格键）
5. 5 轮后查看平均成绩、与标准的对比、个性化点评

按 `Esc` 可以随时返回关卡选择菜单。

## 评级标准

| 平均反应时间 | 评级 | 描述 |
| --- | --- | --- |
| < 220 ms | 世界级 🏆 | 电竞选手、F1 车手等顶尖运动员水平 |
| < 270 ms | 非常快 ⚡ | 优于普通人群 90% 以上 |
| < 320 ms | 良好 ✨ | 明显快于平均水平 |
| < 400 ms | 一般 | 正常成年人区间 |
| ≥ 400 ms | 可以多练练 | 排除疲劳、走神等干扰后再试 |

> 一般人的视觉反应时间在 250–350 ms 之间。

## 本地运行

直接用浏览器打开 `index.html` 即可，无需服务器、无需构建工具。

```bash
open index.html
```

## 在线试玩

已通过 GitHub Pages 部署：**https://mxy1129-oss.github.io/reaction-trainer/**

如果你想 fork 自己玩一份，部署方式：仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`，几十秒后用 `https://<用户名>.github.io/<仓库名>/` 访问。

## 技术

- 纯 HTML + CSS + JS，无任何外部依赖
- 用 `performance.now()` 获得毫秒级计时
- 各关卡最佳成绩存于 `localStorage`
- 支持鼠标点击和空格键，Esc 返回菜单
- 大师模式用 `setInterval` 在等待期随机切换红/黄背景
