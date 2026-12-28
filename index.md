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

My goal has been to become a full-stack AI expert: someone who can lead research, build the product, align stakeholders, lead the team and sell the project. Each role has added to that.

### Research

At USC's Information Sciences Institute, I studied how training data affects language models. I cut the data needed for fine-tuning by 80% while keeping state-of-the-art performance. My research interest now is forecasting that combines text with time series, and how to evaluate it.

### Building

As a student at TD Bank, I prototyped an idea that became the TD MySpend app. At EY, I designed a machine learning platform that the client's data scientists went on to build their own models on. I am currently building TaxOS, an AI agent for tax and financial planning.

### Aligning stakeholders

At EY, I went through models and architecture with engineers, then explained the same choices to the executives who had to make a decision. At RBC, I work with engineers and business teams to agree which problems AI should solve.

### Leading teams

At EY, I was the technical lead for small teams of data engineers and data scientists. I joined RBC in 2023 and now lead AI for client analytics in London.

### Selling

At EY, I was the solution architect on more than five proposals. I designed the solutions, wrote the statements of work and presented to client executives. That work won contracts in finance, healthcare and retail.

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
