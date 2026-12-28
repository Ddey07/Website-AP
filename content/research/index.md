---
title: Research
date: 2026-12-28
type: landing

design:
  spacing: "2rem"

sections:
  - block: markdown-wide
    content:
      title: Research
      text: |
        Modern studies of health no longer observe people once. Smartwatches record movement and heart rate every second, smartphones ask about mood and sleep several times a day, glucose monitors and EEG headbands stream physiology, and location tracking connects all of this to weather, light, and greenspace. The result is **intensive, multilevel, multimodal, longitudinal data collected across space and time**, and it rarely fits the assumptions of classical models.

        The BEATS Lab — **Brain, Environment & Activity across Time & Space** — builds the statistical theory and methods needed to learn from these data. One object sits behind almost everything we do, a **multivariate stochastic process**:

        $$\Large Y_{ij}(s,t)$$

        the measurement of variable $j$ for person $i$, at place $s$ and time $t$. We model how these measurements depend on one another, whatever scale they are on and wherever they were taken, and use the models to understand **brain and mental health, sleep, physical activity, circadian rhythms, and the environment**.

        **On this page:** [Theory & Methods](#theory) · [Digital Health Technologies](#digital-health) · [Environment & Context](#environment) · [Studies & consortia](#studies) · [Funding](#funding)

        The brain-tissue panels show real results. The other figures are illustrations.

  - block: research-pillar
    id: theory
    content:
      title: Theory & Methods
      items:
        - name: Mixed-type data
          figure: mixed
          text: |
            A yes/no headache report, a 1–7 mood rating and a step count live on different scales. We treat each one as a window onto a hidden Gaussian variable, and recover how those hidden variables are correlated from ranks alone. One model then covers continuous, truncated, ordinal and binary data.
          formula:
            - 'V_j = f_j(Z_j)'
            - 'V \sim N(0,\,C)'
            - '\tau_{jk} = F_{jk}(C_{jk})'
          where: '$Z_j$ is the continuous variable behind what we observe, $f_j$ is an unknown increasing function, and $\tau_{jk}$ is Kendall''s rank correlation, which leads back to the hidden correlation $C_{jk}$.'
          links:
            - {name: "Preprint", url: "https://arxiv.org/abs/2205.06868"}
            - {name: "SGCTools (R)", url: "https://github.com/Ddey07/SGCTools"}
        - name: Functional data
          figure: functional
          text: |
            Each person contributes whole curves, such as activity or mood over 24 hours. Multivariate functional PCA finds the main daily patterns across several measures at once and summarizes each person with a few scores, which can serve as digital biomarkers. Our version works for mixed-type measures too.
          formula:
            - 'V_i(t) = \sum_{\ell \ge 1} \xi_{i\ell}\, \phi_\ell(t)'
          where: '$\phi_\ell(t)$ are the main patterns over the day, and $\xi_{i\ell}$ are the scores of person $i$.'
          links:
            - {name: "Preprint (M²FPCA)", url: "https://arxiv.org/abs/2603.11385"}
            - {name: "Statistics in Medicine, 2024", url: "https://doi.org/10.1002/sim.10240"}
            - {name: "J. Multivariate Analysis, 2025", url: "https://doi.org/10.1016/j.jmva.2025.105428"}
            - {name: "M²FPCA (R)", url: "https://github.com/Ddey07/M2FPCA"}
        - name: Spatial graphical models
          images:
            - {src: "uploads/research/bmw-mog-truth.webp", alt: "Section of mouse brain tissue. The gene Mog is shown inside a dashed band where it was hidden from the model.", caption: "Truth: the gene *Mog*, hidden from the model inside the band", width: 800, height: 824}
            - {src: "uploads/research/bmw-mog-recovered.webp", alt: "The same tissue section with the gene Mog predicted inside the band, closely matching the truth.", caption: "Recovered from the other genes", width: 800, height: 824}
          text: |
            Bigraphical Matérn–Whittle (BMW) processes use two graphs. One connects nearby locations, so the model works on any shape of domain. The other connects variables, and a missing link means two variables are conditionally independent across the whole domain.

            The method scales to tens of millions of values. In one section of mouse brain tissue, with 1,122 genes and 19,809 cells, borrowing strength across the learned gene graph cut prediction error for held-out genes by 50 to 91 percent.
          formula:
            - '\mathcal{L}\,w = z'
            - '\mathcal{L}_{ii} = (\kappa_i^2 I + L_\varepsilon)^{\alpha_i/2}'
            - '\mathcal{L}_{ij} = b_{ij}\, I'
          where: '$w$ stacks one spatial field per variable, $z$ is noise, $L_\varepsilon$ is the graph Laplacian over locations, and $b_{ij} = 0$ when the variable graph has no link from $j$ to $i$.'
          links:
            - {name: "Preprint (BMW)", url: "https://arxiv.org/abs/2609.01950"}
            - {name: "Biometrika, 2022", url: "https://doi.org/10.1093/biomet/asab061"}
            - {name: "bmwspatial (Python)", url: "https://github.com/Ddey07/bmwspatial"}
            - {name: "Slides", url: "/uploads/slides/BMW_2026_DD.pdf"}
        - name: Dynamics
          figure: seasons
          text: |
            Relationships change over time. Our dynamic BMW processes let links between variables appear, vanish or change sign. In weekly air-quality data from 288 U.S. sites, the model recovers a known seasonal switch: ozone and nitrogen dioxide are negatively linked in winter and positively linked in summer.

            For one person's data from day to day, we work with dynamic structural equation models, which trace how mood, sleep and activity carry over into the next day.
          formula:
            - 'w_t = R\,w_{t-1} + \eta_t'
            - '\mathcal{L}_t\,\eta_t = z_t'
          where: '$R$ carries each field forward in time, and $\mathcal{L}_t$ holds the variable graph at time $t$.'
          links:
            - {name: "Preprint (dynamic BMW)", url: "https://arxiv.org/abs/2611.18454"}
        - name: Unlinked data
          figure: unlinked
          text: |
            Sometimes the records that connect an exposure to its outcome, or an outcome to its location, are lost. We characterize when the effect of the exposure can still be estimated, and give a variational Bayes method, REPAIR, that does it.
          formula:
            - 'Y = \Pi_X X\beta + \Pi_S W + \varepsilon'
          where: '$\Pi_X$ and $\Pi_S$ are unknown shufflings of the records, $W$ is a dependent (for example spatial) process, and $\beta$ is the effect we want.'
          links:
            - {name: "Preprint", url: "https://arxiv.org/abs/2603.19506"}

  - block: research-pillar
    id: digital-health
    content:
      title: Digital Health Technologies
      items:
        - name: From devices to data
          figure: measure
          text: |
            We work with objective streams from wearables — physical activity ⌚, heart rate ❤️, headband EEG 🎧 and continuous glucose monitoring 🩸 — together with ecological momentary assessment (EMA) 📱, short smartphone surveys of mood, energy, sleep and stress sent several times a day.
        - name: Digital phenotypes
          figure: phenotypes
          text: |
            Patterns of sleep and activity can help tell mood disorders apart. In 2,317 adults who wore wrist accelerometers, major depression went with less and more fragmented activity, and with later timing of sleep and peak activity.
          links:
            - {name: "JAMA Psychiatry, 2024", url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC11170457"}
        - name: Early intervention
          figure: alert
          text: |
            If today's data can warn of what comes next, support can arrive in time. Among 477 people keeping electronic diaries, poorer sleep quality and a drop in energy came before morning headaches, while higher stress came before headaches later in the day.
          links:
            - {name: "Neurology, 2024", url: "https://pubmed.ncbi.nlm.nih.gov/38266217/"}

  - block: research-pillar
    id: environment
    content:
      title: Environment & Context
      items:
        - name: Weather, season and mood
          figure: environment
          text: |
            Mood and sleep respond to where people are and what the weather is like. Among 452 participants, warmer spring days went with better mood, more energy and better sleep in people with bipolar disorder and major depression, and the link was stronger in bipolar disorder. The pattern changed in the fall.
          links:
            - {name: "Journal of Affective Disorders, 2026", url: "https://www.sciencedirect.com/science/article/pii/S0165032725023602"}
            - {name: "Texas A&M story", url: "https://artsci.tamu.edu/news/2026/03/warmer-days-better-moods-its-complicated.html"}
        - name: Place and activity
          figure: places
          text: |
            Location tracking shows where activity happens: at home, at school or in a park. With the SPACES study, we model how the built environment, social networks and physical activity shape one another in young people over the summer.
          links:
            - {name: "SPACES study page", url: "https://www.tprochnow.com/project/summerpa/"}

  - block: markdown-wide
    id: studies
    content:
      title: Studies & consortia we work with
      text: |
        - **mMARCH — Motor Activity Research Consortium for Health.** An international NIMH-led consortium (PI: Kathleen R. Merikangas, NIMH Intramural Research Program; methodological lead: Vadim Zipunnikov, Johns Hopkins) that harmonizes wrist-accelerometry and ecological momentary assessment data across sites to study motor activity, sleep, circadian rhythms and mood disorders. Debangan Dey served as lead analyst for mMARCH during his postdoctoral fellowship at NIMH (2022–2025), and the lab continues to develop methods and analyses for the consortium — including work published in *JAMA Psychiatry* (2024), *Neurology* (2024), and the *Journal of Affective Disorders* (2026). [R package: mMARCH.AC](https://cran.r-project.org/web/packages/mMARCH.AC/index.html)
        - **SPACES — Social and Physical Activity Contexts in the Environment in Summer.** An NHLBI-funded study (K01HL169818; PI: Tyler Prochnow, Texas A&M School of Public Health) in which youth entering grades 7–9 in Bryan and College Station wear an accelerometer for seven days, complete EMA prompts six times daily, and are GPS-tracked, alongside social-network and mental-health surveys, to understand how the built environment, social networks and physical activity shape each other over the summer. We collaborate on the statistical modeling of these intensive, spatially-referenced data. [Study page](https://www.tprochnow.com/project/summerpa/) · [Protocol (JMIR Res Protoc, 2025)](https://www.researchprotocols.org/2025/1/e68667)
        - **REACH on Curious — Real-time Ecological Assessment of the Context of mental and physical Health.** A large-scale smartphone-based study of daily mental and physical health in context, led by the NIMH Genetic Epidemiology Research Branch with the Child Mind Institute. [Preprint (2025)](https://doi.org/10.21203/rs.3.rs-8171682/v1)

  - block: markdown-wide
    id: funding
    content:
      title: Funding & support
      text: |
        - **[NIH Director's Challenge Innovation Award (2026)](https://oir.nih.gov/sourcebook/awards-fellowships-grant-opportunities/directors-challenge-innovation-award-program/2026-directors-challenge-awards#2026-directors-merikangas)** — *Biologic Rhythms and Environmental Contexts in Human Health: Integrating Epidemiology and Circadian Science*. PI: Kathleen Merikangas (NIMH), in collaboration with NIDDK, NHLBI, NIAAA, NIA, NHGRI, Northwestern University, Nathan Kline Institute, Johns Hopkins, U Colorado, Texas A&M, and UT Southwestern. The project expands the NIH Clinical Center's *Rhythms and Blues* study, combining population research with wearable technology, metabolic measurements and genetics to follow 24-hour rhythms over days and seasons. Debangan Dey (Texas A&M, Consultant) will oversee development of data management and analytic strategies for multilevel data, integrating intensive individual-level data with macro environmental factors.
---
