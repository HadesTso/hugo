# 技术博客 · Hugo

个人技术博客，主题 [PaperMod](https://github.com/adityatelange/hugo-PaperMod)（通过 git submodule 引入）。

## 本地运行

需要 Hugo（≥ 0.158，主题要求）：

```bash
# macOS（本机使用的版本）
hugo server -D          # 开发模式，带 draft
hugo server             # 生产预览
hugo --gc --minify      # 构建到 ./public
```

构建产物在 `public/`，可直接用任意静态服务器托管。

## 目录结构

```
.
├── hugo.toml                 # 站点配置（标题、菜单、PaperMod 参数）
├── content/
│   ├── _index.md             # 首页
│   ├── about.md              # 关于我
│   ├── projects.md           # 项目
│   └── posts/                # 文章
├── themes/PaperMod/          # 主题（git submodule）
├── static/                   # 静态资源（图片等）
└── .github/workflows/deploy.yml   # GitHub Pages 自动部署
```

## 部署

推送到 `main` 分支即触发 GitHub Actions 自动构建并发布到 GitHub Pages。

- 站点地址：`https://hades-tso.github.io/hugo/`（以 `hugo.toml` 的 `baseURL` 为准）
- 自定义域名：把 `public/CNAME` 里的域名替换为目标域名，并在域名服务商处把该域名的 CNAME 指向
  `hades-tso.github.io`，同时在仓库 Settings → Pages 填入自定义域名。

## 写新文章

```bash
hugo new posts/my-new-post.md
```

文章 front matter 常用字段：

```yaml
---
title: "标题"
date: 2026-12-23
slug: "url-slug"
tags: ["Go", "数据管道"]
categories: ["posts"]
description: "一句话摘要，用于列表与 SEO"
---
```
