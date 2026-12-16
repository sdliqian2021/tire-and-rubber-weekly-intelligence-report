---
layout: default
title: 首页
description: 经人工审核、由 AI 辅助收集的全球轮胎与橡胶行业公开来源情报。
lang: zh-CN
translation_key: tire-rubber-home
translation_url: /
permalink: /zh/
nav: intelligence
---

{% assign weekly_reports = site.pages | where: "content_type", "weekly_report" | sort: "period_end" | reverse %}
{% assign chinese_reports = weekly_reports | where: "lang", "zh-CN" %}

<header id="topic-intro" class="blog-intro">
  <h1>轮胎与橡胶</h1>
  <div class="intro-notes">
    <p>我的家乡山东有很多轮胎企业。读到一篇谈<a href="https://asiatimes.com/2025/12/how-us-manufacturing-was-gutted-with-a-smile/">美国制造业和“微笑曲线”的文章</a>时，我想到家乡的工厂。按这条曲线的说法，制造环节的附加值最低。放到轮胎行业里，这个说法能解释制造工艺的技术难度和重要性吗？</p>
    <p>我尤其关注中国轮胎企业，也跟踪全球同行从研发、材料采购、制造到销售和售后服务的变化。我特别留意新材料、轮胎测试、智能轮胎和工厂自动化方面的进展。</p>
    <p>整理周报时，我用 AI 帮忙收集资料，优先看企业公告、政府文件、专利和试验数据，再对照媒体报道。</p>
  </div>
</header>

<section id="technical-essays" class="post-section" aria-labelledby="essays-title">
  <h2 id="essays-title">技术随想</h2>
  <div class="post-list">
    {% for essay in site.data.related_essays %}
      <article class="post-preview" data-domains="{{ essay.domains | join: ' ' }}">
        <h3><a href="{{ essay.url_zh }}">{{ essay.title_zh | escape }}</a></h3>
        <p class="report-languages"><a lang="en" href="{{ essay.url_en }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ essay.url_zh }}">中文</a></p>
        <p>{{ essay.description_zh | escape }}</p>
        <p class="post-meta">{{ essay.date }} · {{ essay.label_zh | escape }}</p>
      </article>
    {% endfor %}
  </div>
</section>

<section class="post-section" aria-labelledby="weekly-title">
  <h2 id="weekly-title">每周情报</h2>
  <div class="post-list">
    {% for report in chinese_reports %}
      <article class="post-preview">
        <h3><a href="{{ report.url | relative_url }}">{{ report.title }}</a></h3>
        {% if report.translation_url %}
          <p class="report-languages"><a lang="en" href="{{ report.translation_url | relative_url }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ report.url | relative_url }}">中文</a></p>
        {% else %}
          <p class="report-languages"><a lang="zh-CN" href="{{ report.url | relative_url }}">中文</a></p>
        {% endif %}
        <p class="post-meta">{{ report.period_start | date: "%Y-%m-%d" }}–{{ report.period_end | date: "%Y-%m-%d" }} · {{ report.story_count }} 条情报</p>
      </article>
    {% endfor %}
    {% for report in weekly_reports %}
      {% unless report.translation_key or report.lang == "zh-CN" %}
        <article class="post-preview" lang="{{ report.lang | default: 'en' }}">
          <h3><a href="{{ report.url | relative_url }}">{{ report.title }}</a></h3>
          <p class="report-languages"><a href="{{ report.url | relative_url }}">English</a></p>
          <p class="post-meta">{{ report.period_start | date: "%Y-%m-%d" }}–{{ report.period_end | date: "%Y-%m-%d" }} · {{ report.story_count }} stories</p>
        </article>
      {% endunless %}
    {% endfor %}
  </div>
</section>
