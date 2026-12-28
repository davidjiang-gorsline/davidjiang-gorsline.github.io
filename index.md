---
layout: default
title: David Jiang-Gorsline
redirect_from:
  - /research/
  - /projects/
  - /publications/
  - /notes/
  - /contact/
---

## About

I've spent my career so far working towards being a full-stack AI expert: someone who can lead the research, build the project, align stakeholders, motivate the team, and sell the work.

I started on the research side at USC, studying how training data affects language models. At EY, I picked up much of the rest. I designed machine learning platforms, led small technical teams, explained the trade-offs to executives and pitched for new projects. Now I lead AI for client analytics at RBC, which takes a bit of everything.

[LinkedIn](https://www.linkedin.com/in/davidjianggorsline/) \| [GitHub](https://github.com/davidjiang-gorsline)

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

Outside work, I enjoy rock climbing, jazz saxophone and back-country portaging.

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
  <dt>2020</dt><dd><strong>M.S. in Analytics, LLM research</strong>, University of Southern California</dd>
  <dt>2019</dt><dd><strong>Bachelor of Mathematics</strong>, University of Waterloo. Double major in Mathematical Finance and in Combinatorics and Optimization, with a minor in Speech Communication. Valedictorian, Faculty of Mathematics. Co-op internships included:
    <ul>
      <li>University research, Waterloo</li>
      <li>Venture capital, Toronto</li>
      <li>Health technology, Amsterdam</li>
      <li>Investment banking, Toronto</li>
      <li>Pension fund management, Toronto</li>
      <li>Personal banking startup, Toronto</li>
    </ul>
  </dd>
</dl>

## Publications

**Analysis of feature influence on Covid-19 Death Rate Per Country Using a Novel Orthogonalization Technique**<br>
Gaston Gonnet, John Stewart, Joseph Lafleur, Stephen Keith, Mark McLellan, **David Jiang-Gorsline**, Tim Snider<br>
*medRxiv* preprint, 2021<br>
[[paper](https://doi.org/10.1101/2021.07.02.21259929)]
