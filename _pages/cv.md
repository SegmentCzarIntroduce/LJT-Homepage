---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Education

- Ph.D. in Computer Science, Hong Kong University of Science and Technology, 2024–Present. Supervisor: Professor Junxian He; HKUST NLP Group.
- B.Eng., Shanghai Jiao Tong University, 2020–2024; graduated in June 2024. Previously advised by Professor Junxian He during undergraduate studies at SJTU.

## Research Experience

- February 2025–Present: Research Intern, MINIMAX.
- June 2024–September 2024: Research Intern, Tencent WXG. Advisor: Zifei Shan.
- June 2023–December 2023: Research Intern, Shanghai AI Lab. Advisor: Prof. Yu Cheng.

## Skills and Research Interests

- Natural language processing and machine learning.
- LLM reasoning and reinforcement learning.
- Hallucination in vision-language models (VLMs).
- LLM truthfulness and interpretability.

## Publications

<ul>
  {% assign sorted_publications = site.publications | sort: 'order' | reverse %}
  {% for post in sorted_publications %}
    {% include archive-single-cv.html %}
  {% endfor %}
</ul>

## Honors and Awards

- Zhiyuan Honor Scholarship, Shanghai Jiao Tong University.

## Contact Information

- Email: [jliugi@connect.ust.hk](mailto:jliugi@connect.ust.hk)
- GitHub: [Vicent0205](https://github.com/Vicent0205)
- Google Scholar: [Junteng Liu](https://scholar.google.com/citations?hl=en&user=tbK9jl4AAAAJ&view_op=list_works&sortby=pubdate)
- X (Twitter): @junteng88716710
