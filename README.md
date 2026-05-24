# 反应速度训练 · Reaction Trainer

### 🎮 [点这里立刻试玩 →](https://mxy1129-oss.github.io/reaction-trainer/)

一个用来锻炼反应速度的浏览器小游戏。零依赖，单文件 HTML，打开即玩。

![Play](https://img.shields.io/badge/Play-online-22c55e?style=for-the-badge&logo=github)
&nbsp;
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

## 玩法

1. 点击屏幕中央开始
2. 屏幕变 **红色** 时**不要点**——这是等待阶段
3. 屏幕变 **绿色** 的瞬间，**立刻点击**（或按空格）
4. 连续 5 轮，最后给出平均反应时间和评级

提前点击算失败，本轮不计入成绩、需要重来。最佳成绩会保存在浏览器本地（localStorage）。

## 评级标准

| 平均反应时间 | 评级 |
| --- | --- |
| < 220 ms | 世界级 🏆 |
| < 270 ms | 非常快 ⚡ |
| < 320 ms | 良好 ✨ |
| < 400 ms | 一般 |
| ≥ 400 ms | 可以多练练 |

> 一般人的视觉反应时间在 250–350 ms 之间。

## 本地运行

直接用浏览器打开 `index.html` 即可，无需服务器、无需构建工具。

```bash
open index.html
```

## 在线试玩

可以通过 GitHub Pages 部署：仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`，几十秒后就能用 `https://<用户名>.github.io/<仓库名>/` 访问。

## 技术

- 纯 HTML + CSS + JS，无任何外部依赖
- 用 `performance.now()` 获得毫秒级计时
- 最佳成绩存于 `localStorage`
- 支持鼠标点击和空格键
