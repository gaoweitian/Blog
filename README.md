# 我的个人博客

这是一个使用Jekyll搭建的个人博客，托管在GitHub Pages上，用于分享留学、语言、AI、工作和海外生活的内容。

## 博客特点

- **简约风格**：专注于内容而非复杂的设计
- **Markdown支持**：所有文章使用Markdown格式编写
- **GitHub Pages托管**：简单方便的部署方式

## 本地开发

### 安装依赖

```bash
gem install bundler jekyll
bundle install
```

### 本地运行

```bash
bundle exec jekyll serve
```

然后访问 http://localhost:4000 查看博客。

## 如何发布新文章

1. 在 `_posts` 目录下创建新文件
2. 文件命名格式：`YYYY-MM-DD-文章标题.md`
3. 在文件头部添加YAML前置元数据（Front Matter）：

```yaml
---
layout: post
title: 文章标题
date: YYYY-MM-DD HH:MM:SS +0800
categories: [分类1, 分类2]
tags: [标签1, 标签2]
description: 文章描述（可选）
---
```

4. 在前置元数据后面添加Markdown格式的文章内容
5. 提交到GitHub仓库
6. GitHub Pages会自动构建和部署

## 图片管理

- 将图片放在 `assets/images/` 目录下
- 在Markdown中引用图片的格式：

```markdown
![图片描述]({{ site.baseurl }}/assets/images/图片文件名.jpg)
```

## 自定义配置

编辑 `_config.yml` 文件可以修改博客的配置：
- 站点标题、描述、作者信息
- GitHub Pages URL设置
- 分页设置等

## 主题和样式

- 当前使用GitHub Pages的minimal主题
- 自定义样式可以在 `assets/css/style.css` 中修改

## 部署到GitHub Pages

1. 在GitHub上创建一个新仓库，仓库名推荐为 `username.github.io`
2. 将本地代码提交到这个仓库
3. 在仓库的Settings中，找到GitHub Pages设置
4. 选择Source为main分支或master分支
5. 保存设置后，GitHub Pages会自动构建并部署你的博客