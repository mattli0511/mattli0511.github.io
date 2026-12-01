---
layout: minimal
title: 文章列表
---

<h2 class="m3-section-title">
    <span class="m3-section-title__icon"><i class="fas fa-file-lines" aria-hidden="true"></i></span>
    文章列表
</h2>

{%- assign posts = site.posts -%}

{%- if posts.size > 0 -%}

      <div class="m3-post-list">
      {%- for post in posts -%}
        {%- if post.categories contains 'article' -%}
          {% include post-card.html post=post %}
        {%- endif -%}
      {%- endfor -%}
      </div>

{%- else -%}
  <div class="m3-empty">目前还没有文章，敬请期待！</div>
{%- endif -%}
