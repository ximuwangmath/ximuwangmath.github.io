---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}
1. [**The deformation and construction of Nijenhuis paired modules**](https://dergipark.org.tr/en/pub/ieja/article/1580177)<br>Yunfei Fang, **Ximu Wang**, and Liangyun Zhang. *International Electronic Journal of Algebra* 38 (2025), 52–69.

2. [**Rota–Baxter operators on skew braces**](https://doi.org/10.3390/math12111671)<br>**Ximu Wang**, Chongxia Zhang, and Liangyun Zhang. *Mathematics* 12 (2024), 1671.
<!-- New style rendering if publication categories are defined -->
{% if site.publication_category %}
  {% for category in site.publication_category  %}
    {% assign title_shown = false %}
    {% for post in site.publications reversed %}
      {% if post.category != category[0] %}
        {% continue %}
      {% endif %}
      {% unless title_shown %}
        <h2>{{ category[1].title }}</h2><hr />
        {% assign title_shown = true %}
      {% endunless %}
      {% include archive-single.html %}
    {% endfor %}
  {% endfor %}
{% else %}
  {% for post in site.publications reversed %}
    {% include archive-single.html %}
  {% endfor %}
{% endif %}




<style>#main { background-color: transparent; box-shadow: none; } #main, #main * { color: #fff; text-shadow: 0 1px 3px #000, 0 0 4px #000; } #main a { text-decoration: underline; }</style>
<style>#main .archive > .page__title { display: none; } #main .archive { font-size: 0.9em; } @media (min-width: 64em) { #main .archive { position: relative; left: -102px; } }</style>
<style>@media (min-width: 64em) { #main .archive ol { padding-left: 0; } }</style>
