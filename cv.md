# Brendan M. Fahy, PhD — CV

Location: New York, New York
Citizenship: United States
Web: https://www.brendanfahy.com/
GitHub: https://github.com/f4hy
LinkedIn: https://www.linkedin.com/in/brendan-fahy/
Google Scholar: https://scholar.google.com/citations?user=TXll1UM-cGsC
PDF version: https://www.brendanfahy.com/cv.pdf

## Education

- Ph.D. Physics, Carnegie Mellon University, September 2014
- M.S. Physics, Carnegie Mellon University, May 2012
- M.S. Computational Science, San Diego State University, July 2010
- B.S. Physics, University of California at Santa Barbara, June 2008

## Experience

### Bloomberg LP

**AI Lead Engineer: ASKB** (2024–present)
Architect of Bloomberg's flagship conversational agent.

- Architected ASKB from initial prototype to production, owning the API design, core services, and data model for an agent serving >50,000 user queries/day
- Designed Bloomberg's company-wide LLM tool-calling standard, built before native function calling was available in frontier model APIs
- Scaled out the prototype to an internal managed agents platform enabling teams across Bloomberg to create, experiment with, and serve agents at scale, from prototyping through user facing deployment
- Authored "Scaling to Thousands of Tools" (2024), proposing dynamic tool discovery patterns now emerging industry-wide as skill selection and progressive disclosure
- Designed and implemented the FastAPI service powering the conversational agent, including the PostgreSQL+S3 data model for threads, messages, tool invocations, and reactions, supporting both agent state and the user-facing UI
- Partnered with infrastructure teams to develop tool-deployment servers enabling rapid onboarding of new agent capabilities; this approach accelerated Bloomberg's adoption of MCP
- Technical stack: Python, FastAPI, PostgreSQL, Kubernetes, OpenTelemetry

**Tech Lead: AI Speech Team** (2022–2024)
Built a speech recognition platform from the ground up.

- Developed a standard interface for ASR models, enabling flexible evaluation and deployment
- Built a robust automatic evaluation system to assess multiple models across diverse datasets
- Maintained a Kubernetes cluster to deploy numerous ASR models with per-model SLA management
- Deployed and evaluated OpenAI's Whisper on internal data within two weeks of its release
- Fine-tuned Whisper, WeNet, and Parakeet on internal data to achieve SOTA performance

**ML Engineer: Dialogue Understanding Team** (2018–2021)
Built NLU systems for financial dialogue.

- Developed NER and slot-filling models for detecting equities and related quantities in dialogue
- Created a model to classify intent and perform thread disentanglement of financial conversations
- Early adopter of Kubernetes to deploy ML models at the company
- Created an annotation pipeline for sensitive data in PySpark
- Contributed to open-source PyTorch-Lightning adding fsspec support for better support of cloud storage

### Tachyus Inc.

**Scientific Software Engineer** (April 2017–August 2018)
Lead backend engineer.

- Managed Google Cloud infrastructure; automated provisioning and optimization to reduce compute and storage costs by 80%
- Designed SQL schema and administered data pipelines feeding the customer-facing platform
- Implemented core data aggregation and analysis in F# for type-safe, purely functional data pipelines

### High Energy Accelerator Research Organization (KEK)

**Postdoctoral Researcher** (2014–2017), adviser Shoji Hashimoto
Project: Heavy and light pseudo-scalar meson decay constants from domain wall Lattice QCD.

- Built Python/Pandas pipelines for statistical analysis and correlation of terabytes of Lattice QCD data
- Developed high-performance C++ modules for massively parallel measurements on Stampede, Kraken, and Blue Gene/Q

### Carnegie Mellon University

**PhD Researcher** (2010–2014), adviser Colin Morningstar
Project: Pion-pion scattering phase shifts from Lattice QCD using the stochastic LapH method.

- One of the first ever calculations of π–π scattering from first principles. Required new methods of applying group theory to choose optimal quantities to measure.
- Developed Python fitting software: nonlinear least-squares minimization and custom linear algebra routines for extracting physical quantities from correlated data
- Propagated statistical uncertainties throughout all derived quantities using bootstrap sampling

### San Diego State University

**Masters Student Researcher** (2008–2010), adviser Michael Bromley
Project: Numeric simulation of Bose-Einstein condensates.

- Concurrent 3D solver of the nonlinear Schrödinger equation
- FORTRAN90 with MPI for massively parallel computation across large HPC systems

## Publications

- D. Jiang, H. Zhou, A. Wadhawan, B. Fahy, V. Ramesh, D. Weisberg, D. Derkachevskiy, H. Sheehan, S. Prasad, M. Franceschini. *Earnings25: A Comprehensive 500-Hour Speech Benchmark for Finance*. arXiv:2607.23813 (2026). https://arxiv.org/abs/2607.23813
- H. Zhou, X. Song, B. Fahy, Q. Song, B. Zhang, Z. Peng, A. Wadhawan, D. Jiang, A. Verma, V. Ramesh, S. Prasad, M. M. Franceschini. *Adapting Whisper for Streaming Speech Recognition via Two-Pass Decoding*. INTERSPEECH (2025). https://arxiv.org/abs/2506.12154
- O. Irsoy, R. Gosangi, H. Zhang, M. Wei, P. Lund, D. Pappadopulo, B. Fahy, N. Nephytou, C. Ortiz. *Dialogue Act Classification in Group Chats with DAG-LSTMs*. SIGIR Workshop on Conversational Interaction Systems (2019). https://arxiv.org/abs/1908.01821
- C. Morningstar, J. Bulava, B. Fahy, J. Foley, Y. C. Jhang, K. J. Juge, D. Lenkner, C. H. Wong. *Extended hadron and two-hadron operators of definite momentum for spectrum calculations in lattice QCD*. Phys. Rev. D 88, 014511 (2013).
- J. Bulava, B. Fahy, B. Hörz, K. J. Juge, C. Morningstar, C. H. Wong. *I = 1 and I = 2 π–π scattering phase shifts from N_f = 2 + 1 lattice QCD*. Nucl. Phys. B910, 842–867 (2016).
- M. Tomii, G. Cossu, B. Fahy, H. Fukaya, S. Hashimoto, T. Kaneko, J. Noaki. *Renormalization of domain-wall bilinear operators with short-distance current correlators*. Phys. Rev. D 94, 054504 (2016).
- K. Nakayama, B. Fahy, S. Hashimoto. *Short-distance charmonium correlator on the lattice with Möbius domain-wall fermion and a determination of charm quark mass*. Phys. Rev. D 94, 054507 (2016).
