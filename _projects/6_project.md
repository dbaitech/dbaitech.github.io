---
layout: page
title: Analysis of TF binding predictions
description: Distillation and implementation of a paper
img: assets\img\AF3_prediction.png
importance: 1
category: Computational Biology
related_publications: true
---

Gene expression serves as a key driver of essential biological processes. It begins with transcription, a process that copies DNA into RNA, which is later translated into functional proteins. This step is regulated by Transcription Factors (TFs) which are themselves specialized proteins designed to interact with DNA by recognizing and binding to specific sequence patterns present in the promoters of target genes.

TFs contain multiple domains (parts of a protein their own modular substructure), including the DNA-binding domain (DBD) which generally guides binding preferences towards specific DNA motifs. However, it has been noted that DBD preferences only partially explain in vivo TF-DNA binding. Out of many possible motifs that a DBD would have an affinity for, only a small fraction are bound in cells and there are many factors that could affect the interaction between the DBD and DNA. 

AlphaFold is a revolutionary protein-prediction software created by Google DeepMind inrtoducing the ability to create predictions with subatomic accuracy. In 2024, AlphaFold3 (AF3), extended this to model protein-DNA interactions {% cite Abramson2024 %}. This project investigates whether AF3 takes into account the global contextual dependencies that govern TF-DNA binding when modelling or whether the DBD on its own is sufficient for accurate binding predictions.

For more details, see the report and code available at:

{% assign repo = site.data.repositories.github_repos[1] %}
{% if repo %}
<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo.liquid repository=repo %}
</div>
{% else %}
  <a href="https://github.com/dbaitech/TF-binding-analysis">Evolutionary Game Theory</a>.
{% endif %}