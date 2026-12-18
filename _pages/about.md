---
layout: about
title: about
permalink: /
subtitle:

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  # no more_info: nothing is shown under the photo

selected_papers: false # the full publication list is rendered below instead
social: false # links are shown under the bio instead of at the bottom

announcements:
  enabled: false # no news section
latest_posts:
  enabled: false # no blog posts section
---

<style>
  /* links under the bio */
  .about-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem 1.6rem;
    margin: 1rem 0 2rem;
    font-size: 0.95rem;
  }
  .about-links a i {
    margin-right: 0.35rem;
    color: var(--global-theme-color);
  }
  /* research experience list */
  .experience-list {
    display: flex;
    flex-direction: column;
    margin-bottom: 2rem;
  }
  .experience-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1.5rem;
    padding: 0.9rem 0;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .experience-item:last-child {
    border-bottom: 0;
  }
  .experience-item p {
    margin: 0;
  }
  .experience-item .meta {
    color: var(--global-text-color-light);
    font-size: 0.9rem;
  }
  .experience-item .logo {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 7.5rem;
  }
  .experience-item .logo img {
    max-height: 3.2rem;
    max-width: 7.5rem;
    object-fit: contain;
  }
  @media (max-width: 575px) {
    .experience-item {
      gap: 1rem;
    }
    .experience-item .logo {
      width: 5rem;
    }
    .experience-item .logo img {
      max-width: 5rem;
      max-height: 2.6rem;
    }
  }
</style>

I am a final-year undergraduate student in Computer Engineering at [Sharif University of Technology](https://ce.sharif.ir/).

I am broadly interested in model architecture design and sequence modeling, as well as reasoning and interpretability in vision-language models. I will be a research intern at the [EPFL NeuroAI Lab](https://www.epfl.ch/labs/schrimpflab/), working with [Prof. Martin Schrimpf](https://people.epfl.ch/martin.schrimpf) on brain modeling and LLMs. I also worked with [Ali Behrouz](https://alibehrouz.com/) at Cornell University on memory-based architectures for long video generation. I have worked with [Prof. Mahdieh Soleymani](https://scholar.google.com/citations?hl=en&user=S1U0KlgAAAAJ) at the MLL Lab on reasoning and interpretability in vision-language models, and was a research assistant at the [Qatar Computing Research Institute (QCRI)](https://www.hbku.edu.qa/en/qcri) with [Prof. Ehsaneddin Asgari](https://llm-lab.org/ehsan/).

<div class="about-links">
  <a href="mailto:sadegh803211@gmail.com"><i class="fa-solid fa-envelope"></i>Email</a>
  <a href="https://scholar.google.com/citations?hl=en&user=cM4_v9MAAAAJ"><i class="ai ai-google-scholar"></i>Google Scholar</a>
  <a href="https://github.com/Sadegh-moh"><i class="fa-brands fa-github"></i>GitHub</a>
  <a href="https://www.linkedin.com/in/sadegh-mohammadian-810468281/"><i class="fa-brands fa-linkedin"></i>LinkedIn</a>
</div>

## research experience

<div class="experience-list">
  {% assign experience_entries = site.data.cv.cv.sections.Experience | sort: 'display_order' %}
  {% for entry in experience_entries %}
  <div class="experience-item">
    <div>
      <p><strong>{{ entry.about_name | default: entry.company | escape }}</strong></p>
      <p class="meta">{{ entry.summary | escape }} &bull; {{ entry.date_label | escape }}</p>
      <p>Advisor: {% if entry.supervisor_url %}<a href="{{ entry.supervisor_url | escape }}">{{ entry.supervisor | escape }}</a>{% else %}{{ entry.supervisor | escape }}{% endif %}</p>
    </div>
    {% if entry.logo %}
    <div class="logo"><img src="{{ entry.logo | relative_url }}" alt="{{ entry.logo_alt | default: entry.company | escape }}"></div>
    {% endif %}
  </div>
  {% endfor %}
</div>

<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">publications</a></h2>

<div class="publications">
  {% bibliography --group_by none %}
</div>
