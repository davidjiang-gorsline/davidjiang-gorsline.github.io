---
layout: default
redirect_from:
  - /research/
  - /projects/
  - /publications/
  - /notes/
  - /contact/
---

## About

I lead AI for client analytics at RBC Capital Markets in London. I am interested in how AI moves from research into everyday use, and in how to evaluate it properly along the way.

I studied mathematics at the University of Waterloo, where I was mostly drawn to theory. A student role at TD Bank showed me the applied side: one of the ideas I prototyped there became the TD MySpend app. By the end of my degree, I wanted to know where else mathematics could be useful, and that led me to the M.S. in Analytics at USC.

At USC, I sat in on a doctoral computer science course and was offered a research position at the Information Sciences Institute. I worked there on natural language processing and machine common sense, studying how training data affects language models.

I then spent two years at EY in Canada, helping companies adopt AI. The work involved going through models and architecture with engineers, then explaining the same choices to the executives who had to make a decision.

I joined RBC in 2023, first in Toronto and now in London. The question has stayed much the same throughout: how to take AI from a technical idea to something people use in their work.

## Research interests

- Forecasting that combines text with time series
- Evaluation of forecasting systems, especially avoiding leakage from the future
- Retrieval and memory when conditions change over time

## Publications

- G. Gonnet, J. Stewart, J. Lafleur, S. Keith, M. McLellan, **D. Jiang-Gorsline**, T. Snider. [Analysis of feature influence on Covid-19 Death Rate Per Country Using a Novel Orthogonalization Technique](https://doi.org/10.1101/2021.07.02.21259929). *medRxiv* preprint, 2021.

## Software

- [contextualized-forecasting-evals](https://github.com/davidjiang-gorsline/contextualized-forecasting-evals). An open-source toolkit for evaluating forecasting models that use text and time series. 2026.
- TaxOS. An AI agent for Canadian and UK tax questions and financial planning that runs on the user's own device. In development, 2026.

{% if site.posts.size > 0 %}
## Notes

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) ({{ post.date | date: "%B %-d, %Y" }})
{%- endfor %}
{% endif %}

## Education

- **M.S. in Analytics**, University of Southern California, 2020
- **Bachelor of Mathematics**, University of Waterloo, 2019. Combinatorics and Optimization, and Mathematical Finance. Valedictorian, Faculty of Mathematics.

## Outside work

Rock climbing, jazz saxophone and back-country canoeing. USC has also published [a longer profile](https://viterbigradadmission.usc.edu/programs/masters/student-life/student-profiles/#david-jiang-gorsline) of me.
