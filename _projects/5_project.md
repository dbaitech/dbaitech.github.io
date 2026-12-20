---
layout: page
title: Family Tree Template
description: A Next.js project
img: assets/img/family_tree_1.png
importance: 1
category: Web Dev
related_publications: false
---

Inspired by a desire to preserve and digitally explore family history in a private, accessible way, I developed a Next.js family tree template using the <a href="https://balkan.app/FamilyTreeJS">Balkan Family Tree library</a>. Designed with a clean aesthetic, it allows the user to navigate through different family branches and also gives each family member a dedicated detail page that opens when selected.

The template makes it easy to integrate family data, allowing it to be loaded directly from a JSON or Excel file. This can be particularly useful for visualizing family relationships as you compile and organize your data. For more robust and persistent data storage, the template can also be connected to a PostgreSQL database.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/family_tree_1.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/family_tree_2.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

Feel free to fork the repo and follow the instructions to create your own family tree website!

{% assign repo = site.data.repositories.github_repos[5] %}
{% if repo %}
<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo.liquid repository=repo %}
</div>
{% else %}
  <a href="https://github.com/dbaitech/family-tree">Family Tree</a>.
{% endif %}
