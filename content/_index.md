---
# Leave the homepage title empty to use the site title
title: ""
date: 2026-09-29
type: landing

design:
  # Default section spacing
  spacing: "2rem"

sections:
  - block: hero
    id: hero
    content:
      announcement:
        text: "📄 New preprint: Dynamic bigraphical Matérn–Whittle processes for space-time data."
        link:
          text: Read it
          url: https://arxiv.org/abs/2611.18454
      title: BEATS Lab
      text: |
        <span class="lab-fullform"><b>B</b>rain, <b>E</b>nvironment &amp; <b>A</b>ctivity across <b>T</b>ime &amp; <b>S</b>pace</span><br>
        **Statistics for the rhythms of brain health.**<br>
        We build theory and methods for multivariate stochastic processes to learn from wearables ⌚, smartphone-based ecological momentary assessment (EMA) 📱 and the environment 📍 — and use them to understand how brain and mental health, sleep, physical activity and circadian rhythms unfold. Led by [Debangan Dey](/people/) in the [Department of Statistics, Texas A&M University](https://artsci.tamu.edu/statistics/).
      primary_action:
        text: Meet the team
        url: /people/
        icon: arrow-right
      secondary_action:
        text: Join us
        url: /join/
    design:
      no_padding: true
      css_class: lab-hero

  - block: research-glance
    id: glance
    content:
      title: Research at a glance

  - block: people
    id: team
    content:
      title: The team
      user_groups:
        - Principal Investigator
        - PhD Students
        - Master's Students
        - Undergraduate Students
    design:
      compact: true
      columns: 5
      show_social: false

  - block: markdown-wide
    id: recent-updates
    content:
      title: Recent news
      text: |
        - **🚨 Looking for motivated students to work on statistical and machine learning methods for analyzing data from wearables ⌚️, smartphones 📱, with contextual location information📍!**
        - ⭐ **New course, Fall 2027**: Will teach **[STAT 663: Statistical AI: Foundations of Transformers and LLMs](/courses/)**.
        - 🎤 **December 2026**: Presenting *Doubly-Unlinked Regression for Dependent Data* in an invited session at the **[IISA 2026 Conference](https://www.intindstat.org/conference2026/index)**, Banaras Hindu University, Varanasi, India (Dec 26–30).
        - 📄 **November 2026**: New preprint — *[Dynamic Bigraphical Matérn–Whittle Processes: Learning Dependence Graphs among Spatial-Temporal Fields](https://arxiv.org/abs/2611.18454)* with A. Manna.
        - 🎤 **November 2026**: Presented *[Bigraphical Matérn–Whittle (BMW) Processes for Large Multivariate Spatial Data on General Domains](/uploads/slides/BMW_2026_DD.pdf)* at the Statistics Seminar, Department of Mathematics, **University of Houston** (Nov 12).
        - 🎤 **October 2026**: Presented *[Bigraphical Matérn–Whittle (BMW) Processes for Fast Inference of Big Multivariate Spatial Data on General Domains](/uploads/slides/BMW_2026_DD.pdf)* at the Statistics Seminar Series, Department of Mathematics and Statistics, **University of Maryland, Baltimore County (UMBC)** (Oct 30).
        - 📄 **September 2026**: New preprint — *[Bigraphical Matérn–Whittle (BMW) Processes for Fast Inference of Big Multivariate Spatial Data on General Domains](https://arxiv.org/abs/2609.01950)* with A. Manna and C. J. Geoga.
        - ⚽ **2026**: New preprint — *Do In-Match Hydration Breaks Alter Match Momentum? A Within-Match Case-Crossover Analysis of the 2026 FIFA World Cup*. [arXiv](https://arxiv.org/abs/2607.19783) · [GitHub](https://github.com/Ddey07/wc2026-hydration-momentum).
        - 🏆 **2026**: Our team has won the **[NIH Director's Challenge Innovation Award](https://oir.nih.gov/sourcebook/awards-fellowships-grant-opportunities/directors-challenge-innovation-award-program/2026-directors-challenge-awards#2026-directors-merikangas)** for *Biologic Rhythms and Environmental Contexts in Human Health: Integrating Epidemiology and Circadian Science* (PI: Kathleen Merikangas, NIMH; in collaboration with NIDDK, NHLBI, NIAAA, NIA, NHGRI, Northwestern, Nathan Kline Institute, Johns Hopkins, U Colorado, **Texas A&M**, and UT Southwestern). Debangan Dey (Texas A&M, Consultant) will oversee development of data management and analytic strategies for multilevel data, integrating intensive individual-level data with macro environmental factors.
        - ⚽ **2026**: Built a *[FIFA World Cup 2026 Bracket Predictor](https://debangandey.rbind.io/wc2026/)* with Claude — Monte Carlo bracket odds, live ticket & hotel prices, and a trip planner that ranks your 3 cheapest venues (with day-trip detection and Google Flights links) so you can finally settle the "go or not go" debate.
        - 💻 **2026**: Released *[M²FPCA](https://github.com/Ddey07/M2FPCA)* — an R package for Multivariate Functional Principal Component Analysis of mixed-type functional data (continuous, truncated, ordinal, and binary) via a latent Gaussian copula. Companion to *[SGCTools](https://github.com/Ddey07/SGCTools)*.
        - 📄 **2026**: New preprint — *[Doubly-Unlinked Regression for Dependent Data](https://arxiv.org/abs/2603.19506)* with A. Burman and S. Choudhury.
        - 📰 **2025**: Published *[Associations between daily outdoor temperature and subjective real-time ratings of emotional states and sleep in mood disorder subtypes](https://www.sciencedirect.com/science/article/pii/S0165032725023602)* in **Journal of Affective Disorders** — Featured by Texas A&M: *[Warmer Days, Better Moods? It's Complicated.](https://artsci.tamu.edu/news/2026/03/warmer-days-better-moods-its-complicated.html)*

        [All news →](/news/)

  - block: resume-biography-4
    id: about-pi
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/cv-llt.pdf
    design:
      css_class: light
      background:
        color: light
        image:
          # Add your image background to `assets/media/`.
          filename: white.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false

  - block: cta-card
    id: join-cta
    content:
      title: Work with us
      text: We are looking for motivated PhD, master's and undergraduate students to work on statistical and machine learning methods for wearables ⌚️, smartphones 📱, and contextual location information 📍.
      button:
        text: How to join
        url: /join/
    design:
      card:
        css_class: "bg-primary-700"
---
