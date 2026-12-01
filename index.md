---
layout: splash
title: "Paul Nduta"
permalink: /
header:
  overlay_color: "#0b0f14"
  overlay_filter: 0
excerpt: "ICT Support & Cybersecurity · Networking · Practical Security Labs"
---

<div class="terminal terminal--hero" markdown="0">
  <div class="terminal__bar"><span></span><span></span><span></span><em>paul@v3n: ~</em></div>
  <div class="terminal__body">
    <p><span class="prompt">paul@v3n</span><span class="dim">:</span><span class="path">~</span><span class="dim">$</span> whoami</p>
    <span class="out terminal__identity">Paul Nduta — ICT Support &amp; Cybersecurity</span>
    <span class="out">Building practical experience across IT support, networking and security.</span>
    <p><span class="prompt">paul@v3n</span><span class="dim">:</span><span class="path">~</span><span class="dim">$</span> cat focus.txt</p>
    <span class="out">technical-support · network-infrastructure · web-security · security-monitoring</span>
    <p><span class="prompt">paul@v3n</span><span class="dim">:</span><span class="path">~</span><span class="dim">$</span> ls projects/</p>
    <span class="out">dvwa-lab/ equipment-checkout/ networking-surveillance/ elastic-security/ wazuh-investigation/</span>
    <p><span class="prompt">paul@v3n</span><span class="dim">:</span><span class="path">~</span><span class="dim">$</span> <span class="cursor"></span></p>
  </div>
</div>

<div class="home-intro" markdown="1">
I'm an ICT and cybersecurity student at **Zetech University**, building on practical experience in IT support, networking, systems administration and technical operations. I enjoy understanding how technology works, troubleshooting where it fails and exploring how systems can be made more reliable and secure.

This portfolio documents the projects, labs and lessons behind that journey — including the things that worked, the constraints I encountered and what I learned along the way.
</div>

<div class="home-actions" markdown="0">
  <a class="btn btn--primary" href="{{ '/projects/' | relative_url }}">Explore projects</a>
  <a class="btn btn--inverse" href="{{ '/about/' | relative_url }}">About me</a>
  <a class="btn btn--inverse" href="mailto:paulnduta52@gmail.com">Get in touch</a>
</div>

## Featured work

<div class="project-grid" markdown="0">
  <a class="project-card project-card--link" href="{{ '/projects/dvwa-xampp-security-lab/' | relative_url }}">
    <span class="label">Web application security · Lab</span>
    <h3>DVWA / XAMPP Security Testing</h3>
    <p>A controlled web-security lab used to explore application vulnerabilities, including CSRF and session fixation.</p>
    <span class="card-link">View project <span aria-hidden="true">→</span></span>
  </a>
  <a class="project-card project-card--link" href="{{ '/projects/equipment-checkout-app/' | relative_url }}">
    <span class="label">Application development · Built</span>
    <h3>Equipment Checkout App</h3>
    <p>A Python and Tkinter desktop application for tracking equipment, borrowing and returns.</p>
    <span class="card-link">View project <span aria-hidden="true">→</span></span>
  </a>
  <a class="project-card project-card--link" href="{{ '/projects/networking-surveillance/' | relative_url }}">
    <span class="label">Networking · Field experience</span>
    <h3>Networking &amp; Surveillance</h3>
    <p>Practical experience with network installation, configuration, maintenance and surveillance systems.</p>
    <span class="card-link">View experience <span aria-hidden="true">→</span></span>
  </a>
</div>

<div class="home-more" markdown="1">
[View all projects and technical explorations]({{ '/projects/' | relative_url }}){: .btn .btn--inverse}
</div>

## Latest writeups

{% if site.posts.size > 0 %}
{% for post in site.posts limit:3 %}
- [{{ post.title }}]({{ post.url | relative_url }}) — <span class="dim">{{ post.date | date: "%b %d, %Y" }}</span>
{% endfor %}
{% else %}
Writeups and lab notes will appear here as they are published.
{% endif %}
