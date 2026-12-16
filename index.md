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

<header id="topic-intro" class="blog-intro">
  <h1>Tire &amp; Rubber</h1>
  <div class="intro-notes">
    <p>I recently read <a href="https://asiatimes.com/2025/12/how-us-manufacturing-was-gutted-with-a-smile/">an article on US manufacturing and the “smile curve”</a> that reminded me of the many tire companies back home in Shandong.</p>
    <p>The smile curve puts manufacturing at the bottom, with R&amp;D and marketing adding the most value at either end. But when a company focuses too heavily on R&amp;D and marketing and grows complacent about the returns they bring, it can gradually fall behind in manufacturing. By the time it notices, catching up may be all but impossible.</p>
  </div>
</header>

<section id="technical-essays" class="post-section" aria-labelledby="essays-title">
  <h2 id="essays-title">Technical thoughts</h2>
  <div class="post-list">
    {% for essay in site.data.related_essays %}
      <article class="post-preview" data-domains="{{ essay.domains | join: ' ' }}">
        <h3><a href="{{ essay.url_en }}">{{ essay.title_en | escape }}</a></h3>
        <p class="report-languages"><a lang="en" href="{{ essay.url_en }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ essay.url_zh }}">中文</a></p>
        <p>{{ essay.description_en | escape }}</p>
        <p class="post-meta">{{ essay.date }} · {{ essay.label_en | escape }}</p>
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
