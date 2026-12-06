---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **2024 - Present:** Ph.D. in Computer Science, Hong Kong University of Science and Technology
* **2020 - 2024:** B.Eng., Shanghai Jiao Tong University

Work experience
======
* **2024 - Present:** PhD Candidate, HKUST NLP Group, Hong Kong University of Science and Technology
  * Supervisor: Professor Junxian He
* **2025 - Present:** Research Intern, MINIMAX
* **2024:** Research Intern, Tencent WXG
  * Advisor: Zifei Shan
* **2023:** Research Intern, Shanghai AI Lab
  * Advisor: Prof. Yu Cheng

Skills
======
* Natural Language Processing
* Machine Learning

Publications
======
{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}

Talks
======
{% for post in site.talks reversed %}
  {% include archive-single-talk-cv.html %}
{% endfor %}

Teaching
======
{% for post in site.teaching reversed %}
  {% include archive-single-cv.html %}
{% endfor %}
