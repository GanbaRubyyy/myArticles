# myArticles

> 本仓库内容由 AI Agent 生成整理，仅作个人文章/资料存档与展示。

## 说明

本仓库用于通过 GitHub Pages 发布由 AI Agent 整理生成的文章与清单页面。

- 在线访问：https://ganbarubyyy.github.io/myArticles/
- 首页 `index.html` 是**文章目录**，每篇文章独立成一个 HTML 文件，样式自包含、无外部依赖。
- 生成方式：AI Agent（依据用户提供的资料 / 截图 / 网页内容识别、查证、重排与排版）

## 文章目录

| # | 文件 | 文章 | 归档日期 |
|---|---|---|---|
| 01 | `ai-model-review.html` | AI 模型测试评价对照表（2026-12）—— 16 款国内外主流模型 × 7 个评价维度（免费版易用性、敏感内容处理、速度与稳定、指令理解力、文件兼容性、GitHub 连接、竞技场排名），附 APP/网页端、免费额度速查、GitHub 接入矩阵与场景选型建议 | 2026-12-29 |
| 02 | `bookstore-kindle.html` | 博客来二次亏损：为什么没成为华文世界的 Amazon Kindle？—— Business Insider Taiwan（商业周刊）专栏文章**导读版**（作者陈仰圣），含四个核心判断、十年时间线、两种经营范式对比表 | 2026-12-28（原文 2026-06-23） |
| 03 | `android14-passkey.html` | 国行安卓（Android 14+）Passkey 弹不出来的修复办法 —— credential_service 为 null 的成因，Shizuku + aShell You 写入 Google Credential Manager 服务的完整步骤（无需 Root，含排错与批量写入第三方凭据服务） | 2026-12-28 |
| 04 | `audiophile-test-discs.html` | 12 张经典发烧试音碟汇总清单 —— 按音乐类型 / 试音用途双维度分类，附 Spotify、YouTube 在线试听入口 | 2026-12-27 |
| — | `index.html` | 文章目录（首页，编号按时间倒序，新文章永远排 01） | — |

> 第三方媒体文章一律以上述「导读 / 摘要 + 原文链接」形式归档，不逐字转载全文；本站页面中亦标注了内容归属。

## 其他文件

| 文件 | 说明 |
|---|---|
| `assets/` | 文章内使用的图片（截图等），已压缩为 JPEG |
| `.nojekyll` | 让 GitHub Pages 直接发布静态文件，不走 Jekyll |

## 新增文章约定

1. 在根目录新增一个语义化的 `*.html`（如 `xxx.html`），样式与现有页面保持一致的内联 CSS。
2. 在 `index.html` 的「全部文章」列表中追加一张卡片（编号、标题、摘要、标签、日期）。
3. 在本文的「文章目录」表格中追加一行。
