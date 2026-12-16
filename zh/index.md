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
    <p>最近读到一篇谈<a href="https://asiatimes.com/2025/12/how-us-manufacturing-was-gutted-with-a-smile/">美国制造业和“微笑曲线”的文章</a>，让我想起了老家山东的许多轮胎企业。</p>
    <p>按“微笑曲线”的说法，制造环节的附加值最低，研发和营销则位于附加值最高的两端。可如果企业过分看重研发和营销，沉浸在这两个环节带来的高收益里，就可能在制造上逐渐落后，久而久之，积重难返。</p>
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
