---
layout: page
permalink: /software/
title: Software
description: Open-source research software.
nav: true
nav_order: 2
---

## Live sites

- [Physical Chemistry (LibreTexts), interactive edition](https://ccy5123.github.io/pchem-sim/): the textbook's pages beside 394 interactive demos that follow the reader through chapters 1–32. Made with [book2sim](https://github.com/ccy5123/book2sim).
- [SDL Workflows Explorer](https://ccy5123.github.io/sdl-workflows-explorer/): browse the hardware workflows of closed-loop self-driving laboratories described in 237 published papers (the [sdl-workflows](https://doi.org/10.5281/zenodo.23857125) dataset), and lay out a workflow to compare with the recorded platforms.

---

{% if site.data.repositories.github_users %}

## GitHub users

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

---

{% if site.repo_trophies.enabled %}
{% for user in site.data.repositories.github_users %}
{% if site.data.repositories.github_users.size > 1 %}

  <h4>{{ user }}</h4>
  {% endif %}
  <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo_trophies.liquid username=user %}
  </div>

---

{% endfor %}
{% endif %}
{% endif %}

{% if site.data.repositories.github_repos %}

## GitHub Repositories

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}
