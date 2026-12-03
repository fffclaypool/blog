---
layout: default
title: "Posts"
permalink: /en/
lang: en
---

# Posts

<ul class="post-list">
{% for post in site.posts %}{% if post.lang == 'en' %}
  <li>
    <span class="post-list-date">{{ post.date | date: "%Y-%m-%d" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {% if post.description %}<p class="post-list-desc">{{ post.description }}</p>{% endif %}
  </li>
{% endif %}{% endfor %}
</ul>
