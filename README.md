# 7i7i 作品站 · 原版

单文件网站：`index.html`（内含 CSS + JS，GSAP 走 CDN）。改完推送到 `main`，Vercel 自动部署。

- 原版链接（本仓库部署）：https://portfolio-yushanchas-projects.vercel.app
- 玻璃版（另一个仓库 7i7i-portfolio）：https://portfolio-glass-yushanchas-projects.vercel.app

## 注意

这是原版站。推送到 main 会直接更新线上原版链接，改之前先想清楚；拿不准的改动先在玻璃版仓库试。

## 给 AI 编辑器（Antigravity / Codex 等）的约束

1. 结构不动：loader → topbar → menu → hero → playground → chapIntro → chapters(8章) → resources → footer。未经站主确认不增删区块。
2. 数字必须真实，不许编造下载量、粉丝数、收入。
3. 已知 bug：GSAP CDN 加载失败时 loader 会卡在 0%（registerPlugin 在可用性判断之前）。

## 本地优化流程

```bash
git clone https://github.com/yushancha/7i7i-portfolio-original.git
# 用 Antigravity / Codex 打开文件夹，改 index.html
git add index.html && git commit -m "优化说明" && git push
```
