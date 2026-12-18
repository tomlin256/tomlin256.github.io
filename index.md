---
layout: default
title: Home
---

# Hello, I'm Rob

Welcome to my corner of the web. This is where I'll share projects and updates.

## Projects

You can find my code and projects on [GitHub](https://github.com/tomlin256).

## Updates

{% if site.posts.size > 0 %}
{% for post in site.posts %}
- [{{ post.title | escape }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
{% else %}
There are no updates yet. Check back soon.
{% endif %}
