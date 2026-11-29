---
layout: page
title: Projects
nav_order: 3
groups:
  - title: AI-Mediated Interaction & Sensemaking
    id: ai-sensemaking
    items: [social-media-comment, ai-handbook, ai-fluency, research-journey]
  - title: Social Interaction & Connection
    id: social-connection
    items: [reddit-empathy, moral-disagreement, pavlovian-empathy, social-rejection]
  - title: Design for Wellbeing
    id: wellbeing
    items: [mood-map, body-image-feed, reddit-empathy, pacetodo]
  - title: Projects for Fun
    id: personal
    items: [dream-network]
external_projects:
  - slug: ai-fluency
    title: Assessing AI Fluency
    year: 2026
    month: "07"
    status: Completed
    status_color: "#10b981"
    summary: "An analysis of three years of my ChatGPT conversations shows how my collaboration with AI varied across tasks and over time."
    thumb: /assets/image/ai-fluency/behavior-over-time.png
    tags: [AI Fluency, Longitudinal Analysis, LLM Annotation, Python]
    links:
      article: https://medium.com/@yzhang51/assessing-my-ai-fluency-through-three-years-of-chatgpt-conversations-0c0dc72f6e17
  - slug: research-journey
    title: The Life of Research Ideas
    year: 2026
    month: "10"
    status: Completed
    status_color: "#10b981"
    summary: "An interactive map of how my research ideas evolved, changed direction, and led to published work."
    thumb: /assets/image/research-journey/preview.png
    thumb_align: left
    tags: [AI-Mediated Sensemaking, Interactive Visualization, JavaScript]
    links:
      demo: https://research-journey-chi.vercel.app/
  - slug: body-image-feed
    title: Designing Social Media Feeds for Body Image and Well-being
    year: 2026
    month: "03"
    status: Ongoing
    summary: "A simulated social media study testing how reranking body-image content affects exposure, browsing behavior, and wellbeing."
    thumb: /assets/image/body-image-feed/preview.jpg
    thumb_alt: Illustrated short-post feed with arrows showing posts being reordered
    tags: [Wellbeing, Feed Ranking, LLM Annotation]
---

{% assign all_projects = site.projects | concat: site.ux_projects | concat: page.external_projects %}
{% comment %}Sort by status, year, then month. A year-only entry follows dated entries in the same year.{% endcomment %}
{%- capture project_sort_keys -%}
  {%- for project in all_projects -%}
    {%- if project.status == 'Ongoing' -%}1{%- else -%}0{%- endif -%}
    |{{ project.year | default: '0000' }}-{{ project.month | default: '00' }}|{{ project.slug }};
  {%- endfor -%}
{%- endcapture -%}
{% assign project_order = project_sort_keys | split: ';' | sort | reverse %}

<div id="project-filters" class="project-filters" role="group" aria-label="Filter projects by theme" hidden>
  <button type="button" data-filter="all" aria-pressed="true" aria-controls="project-index">All</button>
  {% for group in page.groups %}
    <button type="button" data-filter="{{ group.id }}" aria-pressed="false" aria-controls="project-index">{{ group.title | escape }}</button>
  {% endfor %}
</div>
<p id="project-count" class="project-count" aria-live="polite" hidden></p>

<div id="project-index" class="projects-grid project-index">
  {% for key in project_order %}
    {% assign slug = key | split: '|' | last %}
    {% assign p = all_projects | where: "slug", slug | first %}
    {%- capture themes -%}
      {%- for group in page.groups -%}
        {%- if group.items contains slug -%}{{ group.id }}{{ ' ' }}{%- endif -%}
      {%- endfor -%}
    {%- endcapture -%}
    {% if p and themes != empty %}{% include project-card.html p=p themes=themes %}{% endif %}
  {% endfor %}
</div>

<script>
  (() => {
    const filters = document.querySelector('#project-filters');
    const buttons = filters.querySelectorAll('button');
    const cards = document.querySelectorAll('#project-index .project-card');
    const count = document.querySelector('#project-count');

    function showProjects(activeButton) {
      const theme = activeButton.dataset.filter;
      let visibleCount = 0;

      for (const card of cards) {
        card.hidden = theme !== 'all' && !card.dataset.themes.split(' ').includes(theme);
        if (!card.hidden) visibleCount += 1;
      }

      for (const button of buttons) {
        button.setAttribute('aria-pressed', String(button === activeButton));
      }
      count.textContent = visibleCount === 1 ? '1 project' : visibleCount + ' projects';
    }

    for (const button of buttons) {
      button.addEventListener('click', () => showProjects(button));
    }
    showProjects(buttons[0]);
    filters.hidden = false;
    count.hidden = false;
  })();
</script>
