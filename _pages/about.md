---
layout: about
title: about
permalink: "/"
subtitle: LLM Inference Tech Lead at NAVER Cloud
profile:
  align: right
  image: prof_pic.jpg
selected_papers: true
social: true
---

I lead the LLM inference team at NAVER Cloud and have run NAVER's production LLM serving since 2020. I work on hardware–software co-design for inference, using real service workloads to build serving systems and to guide hardware with partners including NVIDIA and Samsung. Today my team works on two things. One is making speculative decoding work across many models and services. The other is cutting the cost of agentic workloads, on both open-source and closed models, through KV-cache sharing and offloading.

You can find me on [LinkedIn](https://www.linkedin.com/in/minsub7089), and my experience is in the [CV](/cv/).

<div style="clear: both"></div>

<style>
.news{display:grid;grid-template-columns:5.5rem minmax(0,1fr);column-gap:1rem;row-gap:.45rem;margin:.25rem 0 2rem}
.news-date{color:var(--global-text-color-light);font-variant-numeric:tabular-nums}
</style>

<h2>news</h2>

<div class="news">
<div class="news-date">Nov 2026</div><div>Gave a talk at the vLLM Korea meetup on running speculative decoding in high-throughput serving.</div>
<div class="news-date">Nov 2026</div><div>Our paper <a href="https://arxiv.org/abs/2611.35534">SpecZip</a>, on training speculative drafters from 16× compressed caches, is out on arXiv and under review at MLSys 2027.</div>
<div class="news-date">Sep 2026</div><div>Our paper <a href="https://arxiv.org/abs/2609.14717">Carryover Drafting</a>, on recycling rejected drafts in speculative decoding, is out on arXiv and under review at ICLR 2027.</div>
<div class="news-date">Sep 2026</div><div>Our paper <a href="https://openreview.net/pdf?id=4a3EoxMBfA">PANORAMA</a>, on sharing KV caches across models, is under review at ICLR 2027.</div>
</div>
