---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download CV (PDF)]({{ base_path }}/files/Lutz_Ryan_CV.pdf)

Education
======
* **The Citadel Military College of South Carolina**, Charleston, SC
  * M.S., Computer and Information Sciences (Cybersecurity specialization), expected May 2027
  * NSA National Center of Academic Excellence in Cybersecurity
* **University of North Carolina at Chapel Hill**, Chapel Hill, NC
  * B.S., Computer Science; Minor in Neuroscience, May 2025
  * Research advisor: Prof. Parasara Sridhar Duggirala

Publications
======
{% include pub-styles.html %}
<div class="pub-section">Under review</div>
<div class="pub">
  <div class="pub-title">MetaVul: Agentic Harness Discovery for Vulnerability Detection</div>
  <div class="pub-authors">I. Ceka, A. Garg, <strong>R. Lutz</strong>, T. Zhang, R. Widyasari, G. Kaiser, and B. Ray</div>
  <div class="pub-venue">International Conference on Learning Representations (ICLR), 2027</div>
</div>

<div class="pub-section">In preparation</div>
<div class="pub">
  <div class="pub-title">Structured World-State Reasoning for Agentic Robotic Search</div>
  <div class="pub-authors">F. R. Holt, L. A. Pabon, <strong>R. Lutz</strong>, ..., and M. Pavone</div>
  <div class="pub-venue">Science Robotics</div>
</div>

Research experience
======
* **Cyber-Physical Systems Researcher**, Stanford University, Autonomous Systems Laboratory (ASL), Department of Aeronautics and Astronautics. Jun 2026 – Present
  * Research supervisor: Prof. Marco Pavone
  * Designed and developed validation, testing, and quality-assurance systems for WORLDS, an agent that finds an object described in plain language: parallel reasoners ground the instruction against a structured world state seeded from OpenStreetMap and updated by onboard perception. WORLDS was the agent under test in HAVE WORLDS, an Air Force Test Pilot School project and the first flight test of semantic-based robotic search for search and rescue.
  * Built the CalCity benchmark dataset, an aerial language-grounding benchmark of more than 4,500 description–location pairs over a 137 km² mapped region: developed the simulation data-generation pipelines, generated target locations and natural-language prompts, and designed the dataset's labeling schema.
  * Built the benchmark evaluation framework, which scores each prompt modularly on quantitative and qualitative criteria, driving model improvement. Manuscript in preparation for *Science Robotics*.

* **AI Security Researcher**, Columbia University, Advanced Research in Software Engineering (ARISE) Laboratory. Jun 2026 – Present
  * Research supervisors: Prof. Gail Kaiser and Prof. Baishakhi Ray
  * Designed and implemented core evaluation methodologies for MetaVul, a self-improving framework that discovers agent harnesses for LLM-based vulnerability detection, iteratively refining the scaffolding around code agents using feedback from paired vulnerable and patched functions.
  * Designed the system that sandboxed each agent environment during harness optimization and evaluation.
  * Developed the harness comparison framework, which provided the basis for each round of iterative harness discovery and improvement.
  * Evaluated and compared frontier and small LLMs: optimized harnesses improved pairwise detection accuracy by up to 23.3 points on the 202-pair validation set and 25.8 points on the held-out PrimeVul set (430 pairs), and harnesses optimized with Opus 4.6 transferred to Opus 5 for a 14.7-point gain without re-optimization.

* **Machine Learning for Cyber-Physical Systems Research Assistant**, University of North Carolina at Chapel Hill. Jul 2026 – Present
  * Faculty advisor: Prof. Parasara Sridhar Duggirala
  * Developed a learning-guided falsification approach that uses recurrent neural networks to approximate inverse sensitivity, directing state-space exploration toward safety violations in closed-loop control systems instead of relying solely on stochastic trajectory search.
  * Built a modular simulation testbed for repeated experimentation across thousands of trajectories; trained neural models on 4,000 paired trajectory samples to predict system trajectories over 10-step horizons and estimate sensitivity to perturbations.
  * Evaluated trajectory and sensitivity predictions by RMSE against a zero-sensitivity baseline to quantify predictive improvement.
  * Applied PSY-TaLiRo and simulation-based falsification to test trajectories against safety specifications and search for counterexamples; characterized how small perturbations to initial conditions alter downstream closed-loop behavior.

Professional experience
======
* **Software Systems Engineer**, Modus21, Charleston, SC. Oct 2025 – Present
  * Promoted internally to lead research and development of a handheld counter-unmanned aircraft system (C-UAS) using commercial off-the-shelf spectrum analyzers to detect unauthorized drone signals, supporting defense against surveillance, for use by special forces.
  * Scoped and engineered a minimum viable product under a $1,200 budget, keeping the system within commercial off-the-shelf hardware constraints.
  * Architected mission-critical microservices and reusable APIs (Java, Spring Boot, MySQL) for a scalable information-management backend supporting 200,000+ active-duty Marines.
  * Discovered and patched critical endpoint vulnerabilities to mitigate PIV brute-force vectors, protecting sensitive personnel data and maintaining DoD compliance.
  * Designed, developed, and presented a centralized resume-ingestion application for 150 employees, automating government contract bidding workflows and reducing processing time by 35%.

* **Data Engineer Intern**, AgFirst Farm Credit Bank, Columbia, SC. May 2024 – Sep 2024
  * Led on-premises AI implementation across 15 states for 750+ employees, replacing third-party tools and cutting $250,000 in annual costs.
  * Fine-tuned LLMs on domain-specific corpora and authored safety and governance evaluation frameworks that constrain model outputs within bounded operational guardrails.
  * Wrote an AI security governance framework and research paper informed by threat modeling and AI risk assessments; advised executive leadership on AI strategy and secure deployment.
  * Built secure data pipelines for automated ingestion and transformation, and an internal site delivering AI solutions to 2,500+ association members and 80,000+ farmers.

Certifications and professional development
======
* CompTIA Security+, 2026
* Professional Scrum Developer I, 2025
* Villanova University continuing education (CEUs): Cybersecurity; Encryption and Steganography, 2018
