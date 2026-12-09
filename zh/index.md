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

<header class="blog-intro">
  <h1>轮胎与橡胶情报</h1>
  <div class="intro-notes">
    <p>本页首先汇集与轮胎与橡胶行业相关的全部技术随想——我自己的分析与判断，也是本站最重要的部分；随后是每周整理的全球轮胎与橡胶行业公开来源情报，由 AI 辅助收集并经人工审核。报告按照微笑曲线的五个领域组织：研发与产品开发、材料与供应链、制造、营销与分销、销售与客户服务，并特别关注中国轮胎行业。项目动机、框架和来源策略见<a href="{{ '/zh/about.html' | relative_url }}">关于页面</a>。</p>
    <p lang="en">This is the Chinese home page. All tire-related technical thoughts come first, followed by the weekly public-source intelligence; the <a href="{{ '/' | relative_url }}">English home page</a> lists the same content in English.</p>
  </div>
</header>

<section class="post-section" aria-labelledby="essays-title">
  <h2 id="essays-title">技术随想</h2>
  <p>与轮胎与橡胶行业相关的全部技术随想，发表于<a href="{{ site.primary_site_url }}/zh/">主博客</a>。</p>
  <div class="post-list">
    {% for essay in site.data.related_essays %}
      <article class="post-preview">
        {% if essay.url_zh %}
          <h3><a href="{{ site.primary_site_url }}{{ essay.url_zh }}">{{ essay.title_zh }}</a></h3>
          {% if essay.url_en %}
            <p class="report-languages"><a lang="en" href="{{ site.primary_site_url }}{{ essay.url_en }}">English</a><span aria-hidden="true">|</span><a lang="zh-CN" href="{{ site.primary_site_url }}{{ essay.url_zh }}">中文</a></p>
          {% else %}
            <p class="report-languages"><a lang="zh-CN" href="{{ site.primary_site_url }}{{ essay.url_zh }}">中文</a></p>
          {% endif %}
          {% if essay.description_zh %}<p>{{ essay.description_zh }}</p>{% endif %}
        {% else %}
          <h3 lang="en"><a href="{{ site.primary_site_url }}{{ essay.url_en }}">{{ essay.title_en }}</a></h3>
          <p class="report-languages"><a lang="en" href="{{ site.primary_site_url }}{{ essay.url_en }}">English</a></p>
          {% if essay.description_en %}<p lang="en">{{ essay.description_en }}</p>{% endif %}
        {% endif %}
        <p class="post-meta">{{ essay.date }}</p>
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
