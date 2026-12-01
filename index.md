---
layout: splash
title: "Paul Nduta"
permalink: /
header:
  overlay_color: "#0b0f14"
  overlay_filter: 0
excerpt: "Cyber Security & Forensics Analyst &middot; Networking Technician &middot; ICT Help Desk Technician"
feature_row:
  - title: "Projects"
    excerpt: "A look into my arsenal of toys and tools"
    url: "/projects/"
    btn_label: "./projects"
    btn_class: "btn--inverse"
  - title: "Writeups"
    excerpt: "Notes, labs and walkthroughs from my General ICT, Security and Networking work."
    url: "/writeups/"
    btn_label: "./writeups"
    btn_class: "btn--inverse"
  - title: "About"
    excerpt: "Background, skills and experience in ICT support and security."
    url: "/about/"
    btn_label: "./about"
    btn_class: "btn--inverse"
---

<div class="terminal" markdown="0">
  <div class="terminal__bar"><span></span><span></span><span></span><em>paul@v3n: ~</em></div>
  <div class="terminal__body">
    <p><span class="prompt">paul@v3n</span><span class="dim">:</span><span class="path">~</span><span class="dim">$</span> whoami</p>
    <span class="out">Paul Nduta &mdash; Cyber Security &amp; Forensics Analyst | Networking Technician | ICT Help Desk Technician</span>
    <p><span class="prompt">paul@v3n</span><span class="dim">:</span><span class="path">~</span><span class="dim">$</span> cat skills.txt</p>
    <span class="out">networking &middot; security-research &middot; data-recovery &middot; forensic-analysis &middot; automation &amp; scripting</span>
    <p><span class="prompt">paul@v3n</span><span class="dim">:</span><span class="path">~</span><span class="dim">$</span> ls projects/</p>
    <span class="out">helpdesk-ticketing/&nbsp;&nbsp;equipment-checkout/</span>
    <p><span class="prompt">paul@v3n</span><span class="dim">:</span><span class="path">~</span><span class="dim">$</span> <span class="cursor"></span></p>
  </div>
</div>

{% include feature_row %}

{% if site.posts.size > 0 %}
## Latest writeups

{% for post in site.posts limit:3 %}
- [{{ post.title }}]({{ post.url | relative_url }}) &mdash; <span class="dim">{{ post.date | date: "%b %d, %Y" }}</span>
{% endfor %}
{% endif %}
