---
layout: page
permalink: /repositories/
title: repositories
description: Open-source software I develop or contribute to.
nav: false
nav_order: 2
---

{% for item in site.data.repositories %}
{% if item.url %}{% assign link = item.url %}{% else %}{% assign link = item.repo | prepend: 'https://github.com/' %}{% endif %}
- [{{ item.name }}]({{ link }}): {{ item.description }}
{% endfor %}

More on my [GitHub profile](https://github.com/{{ site.github_username }}).
