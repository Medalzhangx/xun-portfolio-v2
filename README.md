# XUN'S PORTFOLIO · V2（视觉美化版）

个人作品集的视觉美化版本。内容与原仓库 [Medalzhangx/xun-portfolio](https://github.com/Medalzhangx/xun-portfolio) 一致，视觉系统、字体、性能与可访问性经过重新打磨。

- 线上地址：<https://medalzhangx.github.io/xun-portfolio-v2/>
- 部署方式：GitHub Actions → GitHub Pages（推送 `main` 自动发布）

## 目录

- `site/`：完整静态站点（HTML / CSS / JS / 图片 / 字体 / 视频 / PDF）。仓库内的 `site/` 就是最终发布内容，没有构建步骤。
- `.github/workflows/pages.yml`：发布工作流，直接上传 `site/` 并在发布后做线上校验。

## 更新与发布

1. 修改 `site/` 下的文件。
2. 提交并推送到 `main`，工作流会自动发布到 GitHub Pages。
3. 首次发布需要在 Settings → Pages 把 Source 设为 **GitHub Actions**。

## 说明

- 资源路径使用 `/xun-portfolio-v2/` 前缀（GitHub Pages 项目路径），本地预览需要提供相同前缀。
- 视频、PDF 与首页手绘动画直接存放在 `site/assets/`，体积较大属正常。
