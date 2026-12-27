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

# Hi, I'm David Jiang-Gorsline

I've always loved math. What I love even more is finding out what it can do for people.

These days, that means AI. I lead AI for client analytics at RBC Capital Markets in London. AI is amazing technology, and my goal has always been to figure out how it can actually help us.

## How I got here

I'm from Nova Scotia, and I studied math at Waterloo. Back then, I would have been happy trying to solve the Riemann hypothesis.

But I kept getting pulled towards things people could use. In 2014, as a student at TD Bank, I built a few app prototypes and pitched them to executives. One of those ideas became TD MySpend.

Then I went to USC for a master's in analytics. I asked to sit in on a PhD class, managed to keep up, and ended up with a research job. I spent it working on how language models learn common sense. California felt like a dream, and the ambition there was huge.

After USC, I joined EY in Canada to help companies put AI to work. I'd get into the technical details with engineers, then explain the same ideas to executives. I learned that building the model is only half the job. The other half is getting people to use it.

I joined RBC in 2023, first in Toronto and now in London. The technology keeps changing, but my question hasn't: how do we turn it into something people want to use?

## Outside the day job

I built [contextualized-forecasting-evals](https://github.com/davidjiang-gorsline/contextualized-forecasting-evals), an open-source toolkit for testing whether forecasting models are as good as they look. I also co-wrote [a paper on Covid-19 death rates](https://doi.org/10.1101/2021.07.02.21259929) and what might explain the differences between countries.

Away from the computer, I like rock climbing, playing jazz saxophone and back-country canoeing. I also have a longboard, the first thing I bought with my first paycheque after USC.

{% if site.posts.size > 0 %}
## Notes

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) ({{ post.date | date: "%B %-d, %Y" }})
{%- endfor %}
{% endif %}

## Say hello

If you're working out how AI can help the people around you, I'd love to hear about it.

[Email](mailto:david.jianggorsline@gmail.com) · [LinkedIn](https://www.linkedin.com/in/davidjianggorsline/) · [GitHub](https://github.com/davidjiang-gorsline)
