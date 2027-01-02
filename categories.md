---
layout: default
title: 分类
permalink: /categories/
---

<div class="home">
  <h1 class="page-heading">{{ page.title | escape }}</h1>

  <h2 class="post-list-heading">Categories</h2>
  <ul class="post-list">
    {% for category in site.categories %}
      {% assign cat_name = category[0] %}
      <li>
        <span class="post-meta">{{ category[1].size }} 篇文章</span>
        <h3>
          <a class="post-link" href="{{ '/categories/' | append: cat_name | append: '/' | relative_url }}">
            {{ cat_name }}
          </a>
        </h3>
      </li>
    {% endfor %}
  </ul>
</div>
