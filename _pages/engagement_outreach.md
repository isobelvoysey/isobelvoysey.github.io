---
layout: page
permalink: /engagement-outreach/
title: engagement & outreach
description:
nav: true
nav_order: 3
_styles: >
  .outreach-intro {
    max-width: 48rem;
    margin-bottom: 1.5rem;
  }
  .outreach-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
    margin: 1.5rem 0;
  }
  .outreach-card {
    overflow: hidden;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.5rem;
    background: var(--global-card-bg-color);
  }
  .outreach-card__summary {
    position: relative;
    display: grid;
    gap: 0.45rem;
    padding: 1.2rem 3.25rem 1.2rem 1.25rem;
    color: var(--global-text-color);
    cursor: pointer;
    list-style: none;
  }
  .outreach-card__summary::-webkit-details-marker {
    display: none;
  }
  .outreach-card__summary::after {
    position: absolute;
    top: 1rem;
    right: 1.25rem;
    color: var(--global-theme-color);
    content: "+";
    font-size: 1.5rem;
    line-height: 1;
  }
  .outreach-card[open] .outreach-card__summary::after {
    content: "−";
  }
  .outreach-card__summary:focus-visible {
    outline: 3px solid var(--global-theme-color);
    outline-offset: -3px;
  }
  .outreach-card__title {
    font-size: 1.2rem;
    font-weight: 600;
  }
  .outreach-card__description {
    color: var(--global-text-color-light);
  }
  .outreach-card__prompt {
    color: var(--global-theme-color);
    font-size: 0.9rem;
  }
  .outreach-card__content {
    padding: 0.25rem 1.25rem 1.25rem;
    border-top: 1px solid var(--global-divider-color);
  }
  .outreach-card__content > :last-child {
    margin-bottom: 0;
  }
---

<p class="outreach-intro">I engage in a variety of activities to bring communities into research and research into communities.</p>

{% assign engagement_groups = "engagement,outreach" | split: "," %}
{% for group in engagement_groups %}
  {% assign grouped_projects = site.projects | where: "engagement_group", group | sort: "importance" %}
  {% if grouped_projects.size > 0 %}
<section class="outreach-section" aria-labelledby="{{ group }}-heading">
  <h2 id="{{ group }}-heading">{{ group }}</h2>
  <div class="outreach-grid">
    {% for project in grouped_projects %}
    <details class="outreach-card">
      <summary class="outreach-card__summary">
        <span class="outreach-card__title">{{ project.title }}</span>
        <span class="outreach-card__description">{{ project.description | default: "Engagement and outreach project" }}</span>
      </summary>
      <div class="outreach-card__content">
        {{ project.content | markdownify }}
      </div>
    </details>
    {% endfor %}
  </div>
</section>
  {% endif %}
{% endfor %}
