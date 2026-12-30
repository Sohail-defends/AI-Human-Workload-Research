# Source register

Prepared for the independent paper **The Verification Shift**. The register distinguishes what each source supports from what it cannot establish.

| ID | Source | Evidence type | Contribution | Boundary / limitation | Link |
|---|---|---|---|---|---|
| S1 | Torvalds (2026) | Primary mailing-list message, reproduced by LWN | Documents maintainer concern about AI tooling and low-value LLM noise. | Torvalds says he did not calculate statistics; not a quantified study. | https://lwn.net/Articles/1113866/ |
| S2 | Linux kernel security-bug documentation | Official technical documentation | Directly states AI-assisted reports can overload maintainers; gives requirements for concise, evidence-based reports and tested reproducers/fixes. | Applies to Linux kernel security reporting; no public dataset or quantified effect size. | https://docs.kernel.org/process/security-bugs.html |
| S3 | Peng et al. (2023) | Controlled experiment / arXiv paper; GitHub research account reports n=95 | Shows that AI assistance can speed up a bounded JavaScript HTTP-server task. | Specific task and study context; not a general estimate for maintenance or all development. | https://arxiv.org/abs/2302.06590 |
| S4 | Becker et al. (2025) | Randomized controlled trial / arXiv preprint | 16 experienced developers, 246 tasks; reported 19% longer completion time with AI in that setting. | Small participant sample; specific mature open-source repositories and 2025 tool stack; authors caution against broad generalisation. | https://arxiv.org/abs/2507.09089 |
| S5 | DORA (2024) | Large industry survey and statistical modelling | Shows individual productivity and downstream delivery outcomes can move in different directions. | Associations from survey data; not a causal experiment. | https://dora.dev/research/2024/dora-report/2024-dora-accelerate-state-of-devops-report.pdf |
| S6 | Mohamed et al. (2025) | Systematic literature review / arXiv preprint | Synthesises 37 studies; reports benefits and concerns including code quality and cognitive offloading. | The review is available as an arXiv preprint; included studies are methodologically diverse. | https://arxiv.org/abs/2507.03156 |
| S7 | Stack Overflow (2024) | Developer survey | Reports trust and perceived limitations among developers. | Perception data, not objective productivity or verification-time measurement. | https://survey.stackoverflow.co/2024/ai/ |
| S8 | Yang et al. (2024) | Empirical measurement of four years of alerts in one SOC; USENIX Security | Quantifies alert volume and the proportion mapped to successful attacks in that SOC. | One organisation; alert distribution is not universal and not a measure of AI-generated noise. | https://www.usenix.org/conference/usenixsecurity24/presentation/yang-limin |
| S9 | Tilbury & Flowerday (2024) | Scoping review of SOC automation and human factors | Reviews 599 articles; final set of 48; discusses automation bias, complacency and human oversight. | Authors note empirical measurement of automation bias in SOCs remained limited. | https://doi.org/10.3390/computers13070165 |
| S10 | Rieger et al. (2026) | Peer-reviewed journal article; controlled SOC-like lab evaluation | Tests eight LLMs on 178 labelled alerts and compares classification / prioritisation metrics with ML baselines. | Lab dataset; alerts isolated from temporal context; no measurement of human analyst review time. | https://doi.org/10.1016/j.eswa.2026.133194 |
| S11 | Autio et al. / NIST (2024) | Government risk-management profile | Defines generative-AI risks including confabulation and human-AI configuration; recommends validation and monitoring practices. | Risk-management guidance, not a workload experiment. | https://doi.org/10.6028/NIST.AI.600-1 |
| S12 | Loft et al. (2023) | Human-factors experiment (article first online 2021) | Shows verification and workload vary with decision risk in a human-automation setting. | Not a generative-AI or SOC study; used as adjacent evidence only. | https://doi.org/10.1177/00187208211033445 |
| S13 | Wang et al. (2024) | Research article on context-aware alert prioritisation | Provides a design example using alert sequence and analyst history to rank work. | Not a generative-AI study; used for workflow design recommendations. | https://doi.org/10.1016/j.cose.2023.103583 |

## How to read the evidence

- A controlled experiment may support a task-specific causal comparison, but it does not automatically generalise to other work.
- Survey associations and self-reported attitudes are not proof of causation or measured verification time.
- Model false-positive rates indicate a potential source of extra review, but do not by themselves measure how long a human reviewer spends.
- A maintainer statement is evidence of an operational concern, not a quantified prevalence estimate.
- The paper’s verification-shift term is an analytical framework proposed here, not an established construct.
