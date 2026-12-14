---
layout: default
title: AI 技术日报｜Agent / LLM / 多模态 / CV / NLP
---

# AI 技术日报｜Agent / LLM / 多模态 / CV / NLP

每天早上自动生成，聚合 arXiv、Hacker News、Google News、Reddit、实验室技术博客、中文 AI 媒体与科普解读内容，由 AI 聚焦 Agent、大模型、多模态、CV 与 NLP 进行筛选和提炼。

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
