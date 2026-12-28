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

I am interested in how AI moves from research into everyday use, and in how to evaluate it properly along the way.

I studied mathematics at the University of Waterloo, where I was mostly drawn to theory. A student role at TD Bank showed me the applied side: one of the ideas I prototyped there became the TD MySpend app. By the end of my degree, I wanted to know where else mathematics could be useful, and that led me to the M.S. in Analytics at USC.

At USC, I sat in on a doctoral computer science course and was offered a research position at the Information Sciences Institute. I worked there on natural language processing and machine common sense, studying how training data affects language models.

I then spent two years at EY in Canada, helping companies adopt AI. The work involved going through models and architecture with engineers, then explaining the same choices to the executives who had to make a decision.

I joined RBC in 2023, first in Toronto and now in London. The question has stayed much the same throughout: how to take AI from a technical idea to something people use in their work.

## Interests

<div class="columns">
<div markdown="1">

### Research

- Forecasting that combines text with time series
- Evaluation of forecasting systems, especially avoiding leakage from the future
- Retrieval and memory when conditions change over time

</div>
<div markdown="1">

### Professional

- Building AI applications that people use in their daily work
- Helping organisations adopt AI
- AI agents that run on a person's own device

</div>
</div>

Outside work, I enjoy rock climbing, jazz saxophone and back-country canoeing.

## Projects

**TaxOS**<br>
An AI agent for Canadian and UK tax questions and financial planning that runs on the user's own device. In development.<br>
[[code](https://github.com/davidjiang-gorsline/taxOS)]

**contextualized-forecasting-evals**<br>
An open-source toolkit for evaluating forecasting models that use text and time series.<br>
[[code](https://github.com/davidjiang-gorsline/contextualized-forecasting-evals)]

{% if site.posts.size > 0 %}
## Notes

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) ({{ post.date | date: "%B %-d, %Y" }})
{%- endfor %}
{% endif %}

## Timeline

<dl class="timeline">
  <dt>2023–now</dt><dd><strong>RBC Capital Markets</strong>, Toronto, then London</dd>
  <dt>2021–2023</dt><dd><strong>EY</strong>, Toronto, then Montreal</dd>
  <dt>2020</dt><dd><strong>USC Information Sciences Institute</strong>, Los Angeles</dd>
  <dt>2020</dt><dd><strong>M.S. in Analytics</strong>, University of Southern California</dd>
  <dt>2019</dt><dd><strong>Bachelor of Mathematics</strong>, University of Waterloo. Valedictorian, Faculty of Mathematics</dd>
  <dt>2014–2019</dt><dd><strong>Undergraduate internships, co-ops and research</strong>
    <ul>
      <li>University research, Waterloo</li>
      <li>Venture capital, Toronto</li>
      <li>Health technology, Amsterdam</li>
      <li>Banking, Toronto</li>
      <li>Pension fund management, Toronto</li>
    </ul>
  </dd>
</dl>

## Publications

**Analysis of feature influence on Covid-19 Death Rate Per Country Using a Novel Orthogonalization Technique**<br>
Gaston Gonnet, John Stewart, Joseph Lafleur, Stephen Keith, Mark McLellan, **David Jiang-Gorsline**, Tim Snider<br>
*medRxiv* preprint, 2021<br>
[[paper](https://doi.org/10.1101/2021.07.02.21259929)]
