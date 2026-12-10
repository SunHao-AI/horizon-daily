---
layout: default
title: AI 中文日报
---

# AI 中文日报

每天早上自动生成，聚合 Hacker News、Google News、arXiv、Reddit 与中文 AI 媒体的最新动态，由 AI 筛选并生成中文简报。

## 每日简报

<ul>
  {% assign zh_posts = site.posts | where: "lang", "zh" %}
  {% for post in zh_posts limit:30 %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.date | date: "%Y-%m-%d" }}</a>
    </li>
  {% else %}
    <li><em>尚未生成简报，请先手动触发一次 workflow。</em></li>
  {% endfor %}
</ul>

[RSS 订阅]({{ '/feed-zh.xml' | relative_url }})

## 关于

本项目基于 [Horizon](https://github.com/Thysrael/Horizon)（MIT License）构建，使用 GitHub Actions 每日运行并通过 GitHub Pages 发布。
