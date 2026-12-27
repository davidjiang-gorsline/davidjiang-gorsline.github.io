---
layout: default
redirect_from:
  - /research/
  - /projects/
  - /publications/
  - /notes/
  - /contact/
---

<img class="photo" src="{{ '/assets/media/images/avatar.jpg' | relative_url }}" alt="David Jiang-Gorsline" width="120" height="120">

# David Jiang-Gorsline

I lead AI for client analytics at RBC Capital Markets in London. My work sits between engineering and the business: finding problems worth solving with AI, and building products that people use.

## Background

I studied mathematics at the University of Waterloo, where I was mostly drawn to theory. A student role at TD Bank showed me the applied side: one of the ideas I prototyped there became the TD MySpend app. By the end of my degree, I wanted to know where else mathematics could be useful, and that led me to the M.S. in Analytics at USC.

At USC, I sat in on a doctoral computer science course and was offered a research position at the Information Sciences Institute. I worked there on natural language processing and machine common sense, studying how training data affects language models.

I then spent two years at EY in Canada, helping companies adopt AI. The work involved going through models and architecture with engineers, then explaining the same choices to the executives who had to make a decision.

I joined RBC in 2023, first in Toronto and now in London. The question has stayed much the same throughout: how to take AI from a technical idea to something people use in their work.

USC has published [a longer profile](https://viterbigradadmission.usc.edu/programs/masters/student-life/student-profiles/#david-jiang-gorsline).

## Other work

- [contextualized-forecasting-evals](https://github.com/davidjiang-gorsline/contextualized-forecasting-evals): an open-source toolkit for evaluating forecasting models that use text and time series.
- [Analysis of feature influence on Covid-19 Death Rate Per Country Using a Novel Orthogonalization Technique](https://doi.org/10.1101/2021.07.02.21259929): a 2021 preprint with Gaston Gonnet and others.

Outside work, I enjoy rock climbing, jazz saxophone and back-country canoeing.

{% if site.posts.size > 0 %}
## Notes

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) ({{ post.date | date: "%B %-d, %Y" }})
{%- endfor %}
{% endif %}

## Contact

[Email](mailto:david.jianggorsline@gmail.com) · [LinkedIn](https://www.linkedin.com/in/davidjianggorsline/) · [GitHub](https://github.com/davidjiang-gorsline)
