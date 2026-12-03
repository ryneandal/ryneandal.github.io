---
title: home
featured_series: "Making My Notes Useful Again"
---

{% assign series_posts = site.posts | where: "series", page.featured_series | sort: "series_part" %}
{% if series_posts.size > 0 %}
<section aria-labelledby="featured-series">
  <h2 id="featured-series">{{ page.featured_series | escape }}</h2>
  <ol>
    {% for post in series_posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.subtitle | escape }}</a>
      {{ post.excerpt | markdownify }}
    </li>
    {% endfor %}
  </ol>
</section>
{% endif %}

## Posts:
<ul>
{% assign other_posts = site.posts | where_exp: "post", "post.series != page.featured_series" %}
{% for post in other_posts %}
<li> 
    <a href="{{ post.url }}">{{ post.title }}</a>
    
    <p>
    {{ post.excerpt}}
    </p>
    <hr>
</li>
{% endfor %}
</ul>
