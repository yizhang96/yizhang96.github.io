---
layout: page
title: Publications
nav_order: 2
sections:
  - title: Published
    entries:
      - title: Generalization of rejection and acceptance in social networks
        authors: "**Zhang, Y.** & Hackel, L. M."
        detail: "*Journal of Experimental Social Psychology, 122*, 104834 (2026)"
        pdf: https://www.hackellab.org/media/zhang_hackel_2025_jesp.pdf
        osf: https://osf.io/cqa4m
      - title: Reward association with mental states shapes empathy and prosocial behavior
        authors: "**Zhang, Y.** & Hackel, L."
        detail: "*Psychological Science, 36*(9), 691–712 (2025)"
        pdf: https://www.hackellab.org/media/zhang-hackel-2025-psych-science.pdf
        osf: https://osf.io/58wsu
  - title: Manuscripts & Working Papers
    entries:
      - title: Emotion regulation shapes responses to moral disagreement in live conversations
        authors: "**Zhang, Y.**, Helion, C., & Hackel, L."
        detail: Manuscript under review
      - title: Redesign social media feed to promote positive body images and well-being
        authors: "Ge, M., **Zhang, Y.**, Hwang, A. H. C., & Jia, C."
        detail: Manuscript in preparation
      - title: Being seen as prototypical predicts collective identification in social networks beyond friendship ties
        authors: "**Zhang, Y.** & Hackel, L."
        detail: Manuscript in preparation
---

{% for section in page.sections %}
{% unless forloop.first %}<hr class="publication-divider">{% endunless %}
<section class="publication-section" aria-labelledby="publications-{{ forloop.index }}">
  <h2 id="publications-{{ forloop.index }}">{{ section.title | escape }}</h2>
  {% for entry in section.entries %}
  <article class="publication-entry">
    <div class="publication-citation">
      <h3>{{ entry.title | escape }}</h3>
      <div class="publication-authors">{{ entry.authors | markdownify }}</div>
      <div class="publication-detail">{{ entry.detail | markdownify }}</div>
    </div>
    {% if entry.pdf or entry.osf %}
    <div class="publication-links">
      {% if entry.pdf %}
      <a href="{{ entry.pdf }}" aria-label="PDF: {{ entry.title | escape }}" title="PDF">
        <img src="{{ '/assets/image/publications/file-pdf.svg' | relative_url }}" width="16" height="16" alt="">
      </a>
      {% endif %}
      {% if entry.osf %}
      <a href="{{ entry.osf }}" aria-label="OSF: {{ entry.title | escape }}" title="Open Science Framework">
        <img src="{{ '/assets/image/publications/osf.ico' | relative_url }}" width="16" height="16" alt="">
      </a>
      {% endif %}
    </div>
    {% endif %}
  </article>
  {% endfor %}
</section>
{% endfor %}
