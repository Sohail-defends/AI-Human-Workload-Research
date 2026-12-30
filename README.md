# The Verification Shift

## Does Generative AI Reduce Human Workload or Move Work into Verification?

**Independent research paper | Version 1.0 | 29 December 2026**  
**Repository:** `AI-Human-Workload-Research`

This project examines a practical question: when AI makes it cheaper to produce code, bug reports, summaries or security-alert classifications, does it reduce the total work people must do—or does some of that work return as triage, checking, correction and integration?

### Main argument
AI does not automatically increase or decrease workload. Its net effect depends on whether the work removed by automation exceeds the human effort needed to prompt, filter, verify, repair and integrate the output. The paper calls a conditional transfer of effort from production to checking the **verification shift**. This is a proposed analytical term, not an established scientific theory.

### Start here
- [Read the paper (PDF)](Research_Paper.pdf)
- [Read the paper (Markdown)](Research_Paper.md)
- [Open the source register](references/SOURCE_REGISTER.md)
- [Read the methodology note](methodology/methodology.md)

### Key evidence examined
- A controlled GitHub Copilot experiment reported faster completion of a bounded JavaScript task.
- A later randomized trial with experienced open-source developers reported longer completion time in its specific mature-repository setting.
- DORA's 2024 analysis found that individual productivity and downstream delivery measures do not necessarily move together.
- A USENIX Security study measured a large alert burden in one real-world SOC.
- A 2026 journal study tested eight LLMs on 178 labelled SOC alerts and found limitations in false-positive control and prioritisation.
- Linux kernel security-reporting guidance says low-quality AI-assisted reports can overload maintainers.

These studies differ in methods, participants and tasks. Their percentages should not be treated as directly comparable. The paper records those boundaries instead of claiming one universal productivity effect.

### Original figures

![Verification shift workflow](assets/figure_1_verification_shift.png)

![Two coding study results](assets/figure_2_coding_study_contrast.png)

![Workload measurement ledger](assets/figure_3_workload_ledger.png)

All figures were created for this repository. No third-party article figures have been copied.

### Research classification
This is an independent, structured narrative review and comparative case analysis. It is **not** a peer-reviewed journal article, registered systematic review, meta-analysis or original empirical experiment.

### AI-use disclosure
An AI assistant supported source discovery, initial synthesis, drafting, figure generation and document preparation. The human author should inspect the linked sources, make any final interpretive changes and approve the version before publication. Responsibility for the final published work remains with the author.

### Suggested GitHub description
`Independent research on AI productivity, verification burden, software maintenance and SOC alert triage.`
