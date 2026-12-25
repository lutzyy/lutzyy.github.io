---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include cv-styles.html %}
{% include pub-styles.html %}
<div class="cv">
<p><a href="{{ '/files/Lutz_Ryan_CV.pdf' | relative_url }}">Download CV (PDF)</a></p>
{% include cv-education.html label="Education" items=site.data.cv.education %}

<div class="cv-label">Publications</div>
<div class="pub-sub">Under review</div>
<div class="pub">
  <div class="pub-title">MetaVul: Agentic Harness Discovery for Vulnerability Detection</div>
  <div class="pub-authors">I. Ceka, A. Garg, <strong>R. Lutz</strong>, T. Zhang, R. Widyasari, G. Kaiser, and B. Ray</div>
  <div class="pub-venue">International Conference on Learning Representations (ICLR), 2027</div>
</div>

<div class="pub-sub">In preparation</div>
<div class="pub">
  <div class="pub-title">Structured World-State Reasoning for Agentic Robotic Search</div>
  <div class="pub-authors">F. R. Holt, L. A. Pabon, <strong>R. Lutz</strong>, ..., and M. Pavone</div>
  <div class="pub-venue">Science Robotics</div>
</div>

{% include cv-research.html label="Research experience" items=site.data.cv.research %}
{% include cv-section.html label="Professional experience" items=site.data.cv.professional %}
{% include cv-section.html label="Certifications" items=site.data.cv.certifications %}
</div>
