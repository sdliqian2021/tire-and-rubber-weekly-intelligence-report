---
layout: default
title: Home
description: Human-reviewed, AI-assisted public-source intelligence on the global tire and rubber industry.
lang: en
translation_key: tire-rubber-home
translation_url: /zh/
nav: intelligence
---

{% assign weekly_reports = site.pages | where: "content_type", "weekly_report" | sort: "period_end" | reverse %}
{% assign english_reports = weekly_reports | where: "lang", "en" %}

<header class="blog-intro">
  <h1>Tire &amp; Rubber Intelligence</h1>
  <div class="intro-notes">
    <p>This page first gathers all tire-related technical thoughts — my own analysis and judgment, the most important part of this site — followed by weekly public-source intelligence on the global tire and rubber industry, collected with AI assistance and reviewed by a human. The reports are organized around the five areas of the smile curve: R&amp;D and product development, materials and supply chain, manufacturing, marketing and distribution, and sales and customer service, with a special focus on the Chinese tire industry. See the <a href="{{ '/about.html' | relative_url }}">About page</a> for the motivation, framework, and source strategy.</p>
    <p lang="zh-CN">所有内容先以中文写作，再同步发布 English 版本。中文读者可以通过页面顶部的语言切换进入<a href="{{ '/zh/' | relative_url }}">中文首页</a>。</p>
  </div>
</header>

<section class="post-section" aria-labelledby="essays-title">
  <h2 id="essays-title">Technical thoughts</h2>
  <p>All technical thoughts related to the tire and rubber industry, published on the <a href="{{ site.primary_site_url }}/">main blog</a>.</p>
  <div class="post-list">
    {% for essay in site.data.related_essays %}
      <article class="post-preview">
        {% if essay.url_en %}
          <h3><a href="{{ site.primary_site_url }}{{ essay.url_en }}">{{ essay.title_en }}</a></h3>
          {% if essay.url_zh %}
            <p class="report-languages"><a lang="en" href="{{ site.primary_site_url }}{{ essay.url_en }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ site.primary_site_url }}{{ essay.url_zh }}">中文</a></p>
          {% else %}
            <p class="report-languages"><a lang="en" href="{{ site.primary_site_url }}{{ essay.url_en }}">English</a></p>
          {% endif %}
          {% if essay.description_en %}<p>{{ essay.description_en }}</p>{% endif %}
        {% else %}
          <h3 lang="zh-CN"><a href="{{ site.primary_site_url }}{{ essay.url_zh }}">{{ essay.title_zh }}</a></h3>
          <p class="report-languages"><a lang="zh-CN" href="{{ site.primary_site_url }}{{ essay.url_zh }}">中文</a></p>
          {% if essay.description_zh %}<p lang="zh-CN">{{ essay.description_zh }}</p>{% endif %}
        {% endif %}
        <p class="post-meta">{{ essay.date }}</p>
      </article>
    {% endfor %}
  </div>
</section>

<section class="post-section" aria-labelledby="weekly-title">
  <h2 id="weekly-title">Weekly intelligence</h2>
  <div class="post-list">
    {% for report in english_reports %}
      <article class="post-preview">
        <h3><a href="{{ report.url | relative_url }}">{{ report.title }}</a></h3>
        {% if report.translation_url %}
          <p class="report-languages"><a lang="en" href="{{ report.url | relative_url }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ report.translation_url | relative_url }}">中文</a></p>
        {% else %}
          <p class="report-languages"><a lang="en" href="{{ report.url | relative_url }}">English</a></p>
        {% endif %}
        <p class="post-meta">{{ report.period_start | date: "%Y-%m-%d" }}–{{ report.period_end | date: "%Y-%m-%d" }} · {{ report.story_count }} stories</p>
      </article>
    {% endfor %}
    {% for report in weekly_reports %}
      {% unless report.translation_key or report.lang == "en" %}
        <article class="post-preview" lang="{{ report.lang | default: 'en' }}">
          <h3><a href="{{ report.url | relative_url }}">{{ report.title }}</a></h3>
          <p class="report-languages"><a href="{{ report.url | relative_url }}">{% if report.lang == "zh-CN" %}中文{% else %}English{% endif %}</a></p>
          <p class="post-meta">{{ report.period_start | date: "%Y-%m-%d" }}–{{ report.period_end | date: "%Y-%m-%d" }} · {{ report.story_count }} {% if report.lang == "zh-CN" %}条情报{% else %}stories{% endif %}</p>
        </article>
      {% endunless %}
    {% endfor %}
  </div>
</section>
