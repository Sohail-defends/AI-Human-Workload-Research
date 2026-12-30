# The Verification Shift
## Does Generative AI Reduce Human Workload or Move Work into Verification?

**Author:** Sohail-defends  
**Research type:** Independent, structured narrative review  
**Version:** 1.0 | **Date:** 29 December 2026  
**Status:** Non-peer-reviewed research paper; author review recommended

> **Central argument:** AI does not automatically reduce or increase workload. Its net effect depends on whether the work it removes is greater than the human effort required to triage, verify, repair and integrate its output.

![The verification shift workflow](assets/figure_1_verification_shift.png)

## Abstract
Generative AI systems can produce code, bug reports, summaries and security classifications at a pace that is difficult for a human reviewer to match. That speed can reduce the time required for bounded tasks, but it does not guarantee that the whole workflow becomes less demanding. When generated output is inaccurate, repetitive, poorly contextualised or excessive, people may inherit additional work: triage, source checking, testing, correction, integration and ongoing oversight. This paper examines that possibility through a structured narrative review of research and technical evidence from software development, security operations centres (SOCs), human-automation research and AI risk guidance. The evidence is mixed. A controlled GitHub Copilot experiment reported faster completion of a bounded programming task, while a later randomized trial involving experienced open-source developers found longer completion times when AI tools were available in its specific setting. DORA's 2024 survey analysis likewise reported positive individual-level associations alongside weaker downstream delivery estimates. In cybersecurity, a large SOC measurement study documents a substantial pre-existing alert burden, while a 2026 controlled evaluation of eight general-purpose language models found meaningful weaknesses in alert prioritisation and false-positive control. Most directly, current Linux kernel security-reporting guidance states that low-quality AI-assisted reports can overload maintainers. The paper proposes the term verification shift for the conditional transfer of effort from producing an artefact to evaluating and repairing it. It concludes that AI reduces workload only when the time and attention saved exceed the cost of filtering, verification, rework and governance. The review does not claim that AI always increases work, and it identifies direct measurement of human verification time as a major research gap.

**Keywords:** generative AI; verification burden; developer productivity; software maintenance; security operations centre; alert fatigue; human-in-the-loop; automation bias

## 1. Introduction

Generative AI changes the cost of producing digital work. A developer can ask a model to draft code, a researcher can request a summary, and a security analyst can use a model to classify an alert. The first visible result is often speed: text, code or a proposed decision appears quickly. The harder question is what happens after that output arrives. Someone must decide whether it is correct, relevant, safe and useful in the actual environment.

This issue became unusually visible in the Linux kernel community in December 2026. In a Linux 7.4-rc7 mailing-list message dated 13 December 2026, Linus Torvalds said he suspected that many small fixes in the release had been prompted by AI tooling. He explicitly noted that he had not measured the statistics. He then advised contributors to ignore what he called low-value LLM noise during the holiday period. The message is a maintainer's operational observation, not a quantitative study [1].

The Linux kernel's own security-reporting documentation provides stronger operational evidence. It states that a significant fraction of reports received by its security team result from AI-assisted code review and that poor-quality or inaccurate reports create an overload for maintainers. The same guidance asks reporters to provide concise summaries, avoid speculative impact claims, test reproductions and test proposed fixes [2]. This is important because it identifies the specific work that weak AI output can create for humans.

The question is not whether AI is useful or harmful in general. The question is whether the efficiency gained at one stage survives the full workflow. This paper studies that question across two settings where output must be checked: software engineering and security operations.

## 2. Research question and scope

Main research question: Under what conditions does generative AI reduce total human workload, and under what conditions does it transfer work into triage, verification and rework?

The analysis addresses three supporting questions:

- RQ1. What do controlled studies and field research report about the effect of AI assistance on software-development time and delivery outcomes?
- RQ2. What happens when AI is used to generate or prioritise bug reports and security alerts that still require human judgement?
- RQ3. Which workflow and governance practices can reduce avoidable verification effort while preserving human oversight?
The scope is deliberately limited to workplace tasks where a human remains responsible for accepting, rejecting, testing or acting on AI output. It does not assess the total economic effect of AI, employment displacement, model training costs or every form of automation. It also does not attempt to measure the workload of all workers or all industries.

## 3. Key concepts

### 3.1 Output speed is not the same as end-to-end productivity

Generation speed measures how quickly a system produces an artefact. Task time measures how long a person takes to complete a defined task. End-to-end productivity also depends on whether the result works, meets requirements, can be maintained and reaches the intended user without creating unacceptable downstream work. A fast draft that requires extensive repair can be a poor productivity outcome.

### 3.2 Verification burden

Verification burden is the human effort required to establish whether generated output is accurate, relevant, complete, safe and fit for use. It may include reading, checking citations, reproducing a bug, running tests, comparing with source logs, identifying duplicates, correcting errors and recording the decision. The burden can be measured in time, cognitive effort, interruptions and risk exposure; these dimensions should not be collapsed into one number without explanation.

### 3.3 The verification shift

This paper uses verification shift as a proposed analytical term. It describes a change in the location of human effort: less time may be spent creating an initial artefact, while more time is spent filtering, checking, repairing and integrating AI-generated artefacts. The term is not presented as an established theory or as proof that total workload necessarily rises.

### 3.4 Related terms

A false positive is an alert incorrectly labelled as malicious. Precision is the proportion of items labelled positive that are truly positive; low precision means many flagged items are wrong. Recall is the proportion of genuine positives that a system successfully identifies; low recall means more genuine items are missed. Alert fatigue describes the reduced attention or effectiveness that can result when analysts face persistent high volumes of alerts. Automation bias is the tendency to over-rely on an automated recommendation, while automation complacency refers to reduced vigilance when people depend heavily on automation [9, 11].

## 4. Methodology

### 4.1 Design

This paper uses a structured narrative literature review and comparative case analysis. It is an independent, desk-based synthesis of published research, technical documentation and primary operational statements. It is not a systematic review, meta-analysis or original experiment. No human participants were recruited and no private company data were collected.

### 4.2 Source discovery and selection

Sources were identified through searches of academic repositories and publisher pages (including arXiv, USENIX, PubMed, MDPI, Elsevier and university repositories), standards and technical documentation (NIST and the Linux kernel project), and named research publications (DORA and Stack Overflow's Developer Survey). Searches were conducted on 29 December 2026. Search phrases included combinations of: generative AI developer productivity; AI code verification; AI-generated bug reports; Linux kernel AI reports; SOC alert fatigue; LLM alert triage; automation bias; human-automation verification; and NIST generative AI risk.

Sources were prioritised when they met at least one of these criteria: (a) a controlled or empirical study with described methods; (b) a peer-reviewed review or conference paper; (c) official technical documentation describing an operational workflow or known failure mode; or (d) an authoritative risk-management framework. Opinion or commentary was used only to document the Linux maintainer case and was not treated as quantitative evidence. The source register in this repository records each source's type, contribution and limitations.

### 4.3 Synthesis approach

Evidence was grouped into software development, security operations and human-automation governance. The comparison focuses on outcome measures and study context. In particular, the review distinguishes: task completion time; perceived productivity and trust; software delivery outcomes; automated classification quality; alert volume; and direct human verification effort. These measures are related but not interchangeable.

### 4.4 Methodological boundaries

The search was structured but not exhaustive. Search ranking and public availability may affect which sources were found. Study settings differ substantially, so results are not combined into a single average effect. Observational associations are not interpreted as causal effects. A finding about model false positives is not treated as a direct measurement of analyst time unless the study actually measured that time.

## 5. Evidence from software development

### 5.1 AI can reduce time in bounded tasks

Peng, Kalliamvakou, Cihon and Demirer reported a controlled experiment in which professional developers used GitHub Copilot to implement a JavaScript HTTP server. The associated GitHub research account describes 95 developers randomly split into two groups. Developers with Copilot completed the task 55% faster on average; the research paper reports a 55.8% reduction in completion time [3]. This is evidence that AI assistance can reduce time for a defined programming task. It is not evidence that every development workflow becomes 55.8% faster. The task was bounded, and the result should not be generalised to maintenance of large, unfamiliar or safety-critical codebases.

### 5.2 A real-project trial found the opposite in its setting

Becker, Rush, Barnes and Rein conducted a randomized controlled trial involving 16 experienced open-source developers and 246 tasks in mature repositories. The developers had, on average, about five years of experience with the projects. The study reported that allowing AI tools increased completion time by 19% in that experiment, even though participants had expected a speed-up [4]. The authors explicitly state that the result does not show that AI fails to speed up most developers, or that it fails in other fields. They identify the mature-project setting, task complexity and the limits of the study environment as relevant boundaries [4].

The two experiments do not contradict each other in a simple sense. They tested different participants, tools, tasks and work environments. Together, they show why a single productivity percentage is misleading. AI may help with a relatively self-contained implementation task while offering less benefit when work depends on detailed knowledge of a large existing codebase.

### 5.3 Organisational productivity is more complicated than individual speed

DORA's 2024 State of DevOps report analysed survey responses from nearly 3,000 working professionals in that year's research cycle, within a research programme that had collected input from roughly 39,000 professionals over a decade. Its model estimated that a 25% increase in individual AI adoption was associated with a 2.1% increase in individual productivity. Yet the report also estimated that a 25% increase in AI adoption was associated with a 1.5% decrease in delivery throughput and a 7.2% decrease in delivery stability [5]. The report cautions that these are complex relationships and discusses a possible connection between faster code generation, larger changes and less stable delivery.

These DORA estimates are survey-based relationships, not proof that AI caused a decline. The report's value for this paper is different: it shows that improving one part of a workflow does not automatically improve the whole delivery system. Faster code generation, faster review and better perceived productivity can coexist with weaker downstream performance if testing, change size, integration or other controls do not keep pace [5].

### 5.4 The wider literature points to mixed effects

A 2025 systematic literature review by Mohamed, Assi and Guizani synthesised 37 studies on LLM assistants and software-developer productivity. It identified benefits such as faster development and reduced code-search effort, but also concerns about cognitive offloading, reduced team collaboration and inconsistent code quality. The authors noted gaps in longitudinal and team-level evaluation [6]. Because the review itself is available as an arXiv preprint, it is treated here as a useful synthesis rather than as a final consensus statement.

The 2024 Stack Overflow Developer Survey found that 43% of respondents trusted the accuracy of AI tools, while 31% were skeptical; 45% of professional developers said AI tools were bad or very bad at complex tasks [7]. These figures report developer attitudes, not measured error rates or time spent checking output. They nevertheless help explain why some organisations require review rather than allowing generated code to enter production unchecked.

![Comparison of two coding experiments](assets/figure_2_coding_study_contrast.png)

## 6. Evidence from cybersecurity operations

### 6.1 Security teams already work under alert pressure

Yang and colleagues analysed four years of network-alert logs from one real-world SOC: 115 million alerts collected from 2018 to 2022. The SOC faced approximately 24,000 to 134,000 alerts per day. In that dataset, 0.01% of alerts were associated with successful attacks; 27% related to attack attempts that did not result in compromise, and 49% were benign triggers with business-justified explanations [8]. These figures belong to one organisation and should not be treated as universal SOC rates. They show that security monitoring can already produce a large queue of items requiring context and triage, even before considering LLM-generated reports.

### 6.2 General-purpose LLMs can add classification noise

Rieger, Shah, Alam and Hossain evaluated eight general-purpose LLMs using 178 manually labelled alerts in a controlled SOC-like lab. The dataset contained 104 alerts labelled true positive and 74 labelled false positive. The study compared LLM performance with traditional machine-learning baselines and measured accuracy, precision, recall, F1 score, false-positive rate, runtime and cost [10]. It found that some LLMs achieved strong recall, but false-positive rates were high for several models. Alert-priority assignment was less reliable than binary classification, and lightweight baselines such as a Linear Support Vector Machine achieved a stronger F1 score than the best reported LLM classification result in the comparison [10].

The study's limitations are especially important. The alerts were generated in a lab environment intended to simulate SOC conditions; much of the activity came from Windows systems and Atomic Red Team; the alerts were evaluated individually without preceding or subsequent event context; and the authors did not measure the qualitative usefulness of the responses to analysts or the analysts' actual verification time [10]. The results therefore demonstrate model-performance risks, not a direct measurement of increased human workload. The reasonable inference is narrower: if such models are deployed without suitable filters and context, false positives and poor prioritisation can create additional review work.

### 6.3 Human factors complicate automation

Tilbury and Flowerday reviewed 599 articles and included 48 in their scoping review of automation bias and complacency in SOCs. They describe how automation can help process large volumes of alerts, but can also encourage over-reliance, reduced vigilance and inappropriate trust. They identify ambiguity as a reason that human oversight remains important. The authors also note a gap: at the time of their review, the SOC literature had not empirically measured automation bias as a construct [9]. This caveat prevents the paper from presenting automation bias as a fully quantified explanation for every SOC problem.

Adjacent human-factors research provides experimental evidence that verification decisions depend on context and perceived risk. Loft and colleagues studied human-automation teaming with a decision aid that was not always reliable. Participants were more likely to verify or reject incorrect automated advice for higher-risk decisions, and they reported greater workload for those decisions [12]. This was not a generative-AI or SOC experiment, so it is supporting evidence about human-automation behaviour, not a direct estimate of LLM review costs.

### 6.4 Maintainers describe an operational verification problem

The Linux kernel security team gives unusually direct guidance about AI-assisted submissions. It says that a significant fraction of reports are based on AI-assisted code reviews and that poor quality or accuracy can overload maintainers. It identifies recurring problems: reports are too long; formatting makes key information harder to find; impact claims may invent consequences that do not follow from the kernel threat model; reproductions may not work; and proposed fixes may be untested [2]. Each problem transfers work to the maintainer, who must separate evidence from speculation, attempt reproduction and decide whether the issue deserves action.

Torvalds' 13 December 2026 message is consistent with this documentation but should be interpreted carefully. He suspected that many small fixes had been pointed out by AI tools, stated that he had not counted them, and advised maintainers to ignore low-value LLM noise during the holiday period [1]. The message illustrates a workflow concern; it does not quantify how many reports were wrong or how much time they consumed.

## 7. Cross-domain analysis: where the work moves

Across software engineering and SOC operations, the same pattern can occur. AI reduces the cost of producing a candidate result. That can be valuable. But when output volume grows faster than the ability to filter and validate it, a new queue forms downstream. A developer receives code that must be checked; a maintainer receives a bug report that must be reproduced; an analyst receives a classification that must be checked against event context.

The work is not necessarily transferred one-for-one. AI can remove repetitive work, help discover issues that humans would miss and improve access to information. The shift becomes costly when the output is wrong, duplicated, poorly scoped, unsupported or detached from the operating context. It also becomes costly when an organisation rewards volume of generated output instead of verified outcomes.

Three mechanisms recur in the evidence:

- Volume effect: lowering the cost of generating reports, patches or classifications can increase the number of items that arrive for review. A larger queue can create more triage and interruption, even if each item is quick to generate.
- Quality and context effect: errors, unsupported impact claims, missing event context or weak prioritisation require humans to investigate, correct or reject the output. The Linux documentation and 2026 SOC evaluation provide concrete examples [2, 10].
- Accountability effect: the organisation may allow a model to draft or recommend, but a human still has to justify deployment, escalation, closure or remediation. As task risk rises, verification becomes more consequential. NIST identifies confabulation and risky human-AI configurations, including over-reliance and automation bias, as generative-AI risks [11].
Figure 1 summarises the workflow. Figure 2 places two different coding experiments side by side to show why the effect varies with task design. Figure 3 provides a practical ledger for measuring whether total effort has fallen or simply moved.

## 8. A proposed measurement framework

The central practical proposal is to measure the full human work cycle, not just generation time. For a defined task, record the baseline human time and the AI-assisted time spent on prompting, context setup, waiting, output triage, verification, testing, correction, integration and monitoring.

A simple accounting identity is:

> Net time saved = baseline human time − (AI interaction time + verification time + rework time + integration and oversight time).

If the result is positive, the AI-assisted process saved time for that task. If it is negative, total human time increased. This is a proposed accounting framework, not a validated universal formula. Some costs are shared across tasks, and time alone does not capture attention, risk or work quality.

A useful evaluation should therefore report at least five measures: (1) end-to-end task time; (2) error rate and severity; (3) verification and rework time; (4) downstream quality or delivery outcome; and (5) human interruption or cognitive-load indicators. For SOCs, teams should also report precision, recall, false-positive rate, false-negative rate, escalation quality and the number of alerts requiring manual investigation. A system should not be declared successful merely because it produces more alerts or drafts per hour.

The framework should be applied to matched tasks wherever possible. Compare the same class of work with and without AI, define the quality threshold before the test, and record both accepted and rejected output. This reduces the risk of mistaking a higher volume of code or alerts for higher productivity.

![Workload measurement ledger](assets/figure_3_workload_ledger.png)

## 9. Practical recommendations

### For software teams and open-source maintainers

- Require evidence-first bug reports: a concise summary, affected version and code path, tested reproduction, observed impact and supporting logs. Ask contributors to separate facts from hypotheses and to test proposed fixes. These practices match the Linux kernel's own recommendations [2].
- Use automated checks before human review: formatting, static analysis, unit tests, deduplication and repository-specific validation. A report that fails basic checks should not be escalated as a high-confidence finding.
- Limit batch size. A rapid increase in generated code should not bypass normal review, test and integration discipline. DORA's analysis specifically raises concern that larger changes can undermine delivery stability [5].
### For SOCs and security teams

- Use AI for bounded assistance, not unreviewed authority. It can summarise, group or propose a priority, but high-impact containment, closure and escalation decisions should retain accountable human review.
- Deduplicate and enrich alerts before presenting them to analysts. Link each AI explanation to the underlying event fields, timestamps, host, account and supporting telemetry. Context-aware prioritisation research such as AlertPro illustrates how alert history and sequence context can improve ranking [13].
- Measure false-positive and false-negative costs separately. Overly aggressive escalation creates noise; aggressive suppression can hide attacks. Validate thresholds against local ground truth rather than assuming model confidence equals correctness.
### For organisations deploying generative AI

- Define who is responsible for review, what output may be automated, which actions require approval and how errors are reported. NIST's Generative AI Profile recommends organisational roles, measurement, evaluation and review of sources and citations [11].
- Track the full workflow. Record the number of generated items, accepted items, rejected items, duplicates, time spent reviewing, rework and downstream incidents. Review those metrics by task type and risk level.
- Preserve a route for challenge and correction. People should be able to inspect evidence, override an AI recommendation and report a systematic failure. Human review should be meaningful rather than a signature applied after the decision has effectively been made.
## 10. Research gaps and a testable agenda

The most important gap is the lack of direct, independent measurement of human verification effort across realistic workflows. Many studies measure task completion time, output quality, model accuracy or alert classification. Fewer measure the time humans spend checking and repairing AI output, and fewer still measure that burden over long periods in operational teams.

Future research could run a controlled, within-team study in which comparable tasks are assigned to AI-assisted and non-AI workflows. The protocol should log active time for creation, prompting, triage, verification, rework and integration. Reviewers should use predefined acceptance criteria and blind scoring where feasible. Outcomes should include functional correctness, security severity, maintainability and reviewer confidence, not just speed.

For SOC research, a stronger design would use a real, privacy-protected alert stream with chronological context, known ground truth and analysts from different experience levels. It should record how long an analyst spends on each alert, how often an AI recommendation is overturned, whether priority levels change after context is added, and whether missed incidents or unnecessary escalations increase. Synthetic or isolated alert datasets can be useful for controlled testing, but they cannot fully reproduce an operational SOC.

A cross-domain research programme should also examine whether verification effort falls as tools improve, whether repeated exposure changes human trust, and whether automation moves work to other roles such as reviewers, maintainers, incident commanders or platform engineers. These questions are more informative than asking whether AI is simply good or bad for productivity.

## 11. Limitations

This paper is a narrative synthesis rather than a registered systematic review. The source set is selective and may omit relevant studies. The evidence also spans different years, tools, user groups, tasks and definitions of productivity. The results cannot be pooled into a single effect size.

The GitHub Copilot experiment used a bounded programming task, while the METR study examined experienced contributors working in mature repositories. Their reported percentages are not directly comparable [3, 4]. DORA's estimates are based on survey analysis and should not be read as causal effects [5]. The Stack Overflow survey records perceptions rather than objective verification costs [7].

The 2026 SOC LLM study used a controlled lab dataset of 178 alerts and did not measure analysts' actual review time. The large SOC alert measurement study came from one organisation, so its alert distribution should not be generalised to every SOC [8, 10]. The SOC automation scoping review also notes that empirical measurement of automation bias in SOCs was limited at the time of publication [9].

Finally, the Linux kernel example is highly informative but context-specific. Kernel maintainers work with specialised code, threat models and public contribution workflows. Their experience cannot be assumed to represent every development team. The paper uses the case to identify mechanisms, not to estimate an average workload effect.

## 12. Conclusion

The evidence supports a conditional conclusion. Generative AI can reduce human workload when it removes repetitive work, produces high-quality results, fits the user's context and passes reliable automated checks. It can also move work into verification when it generates too much low-quality or poorly grounded output for people to review efficiently. In those circumstances, the apparent saving at the point of generation may be offset by triage, checking, correction and integration.

The Linux kernel's current guidance makes this problem concrete: AI-assisted reports can help find issues, but poor reports can overload maintainers and should be supported by concise evidence, working reproductions and tested fixes [2]. The software-development and SOC studies show why the effect cannot be reduced to one universal productivity number. Some tasks become faster; others do not. Automated alert classification may help, but weak prioritisation or high false-positive rates can create noise [3-10].

The practical test is therefore straightforward: measure the work that remains after the AI has produced its answer. The useful system is not the one that generates the most content. It is the one that helps people reach correct, defensible outcomes with less total effort and without shifting hidden costs onto reviewers and maintainers.

## Figures

1. **Figure 1.** Proposed verification-shift workflow. Original diagram created for this paper.
2. **Figure 2.** Two coding experiments with different tasks and settings. The percentages are not directly comparable.
3. **Figure 3.** Proposed accounting framework for measuring total human effort. Conceptual model; not empirically validated.

## AI-use disclosure

An AI assistant was used to support source discovery, initial synthesis, drafting, figure generation and document preparation. The sources linked in the reference list should be checked by the human author before publication. The author retains responsibility for the final interpretation, any edits, and the decision to publish. No original experiment or participant data are claimed in this paper.

## References

[1] Torvalds, L. (2026, December 13). Linux 7.4-rc7 [message to the Linux Kernel Mailing List]. LWN.net reproduction of the mailing-list message; original archive linked in the article.  
    https://lwn.net/ml/all/CAHk-=wg%2BYoaaypJr9FubZPmc2mfMyXKQ3jd1hxu28ZQsH9M5QA@mail.gmail.com/

[2] Linux kernel developers. (n.d.; accessed 2026-12-29). Security bugs: Responsible use of AI to find bugs. Linux kernel documentation.  
    https://docs.kernel.org/process/security-bugs.html

[3] Peng, S., Kalliamvakou, E., Cihon, P., & Demirer, M. (2023). The impact of AI on developer productivity: Evidence from GitHub Copilot. arXiv:2302.06590.  
    https://arxiv.org/abs/2302.06590

[4] Becker, J., Rush, N., Barnes, E., & Rein, D. (2025). Measuring the impact of early-2025 AI on experienced open-source developer productivity. arXiv:2507.09089.  
    https://arxiv.org/abs/2507.09089

[5] DORA. (2024). Accelerate State of DevOps Report 2024 (v. 2024.3). Google Cloud.  
    https://dora.dev/research/2024/dora-report/2024-dora-accelerate-state-of-devops-report.pdf

[6] Mohamed, A., Assi, M., & Guizani, M. (2025). The impact of LLM-assistants on software developer productivity: A systematic literature review. arXiv:2507.03156.  
    https://arxiv.org/abs/2507.03156

[7] Stack Overflow. (2024, July 24). 2024 Developer Survey: AI tools and developer trust.  
    https://survey.stackoverflow.co/2024/ai/

[8] Yang, L., Chen, Z., Wang, C., Zhang, Z., Booma, S., Cao, P., Adam, C., Withers, A., Kalbarczyk, Z., Iyer, R. K., & Wang, G. (2024). True attacks, attack attempts, or benign triggers? An empirical measurement of network alerts in a security operations center. Proceedings of the 33rd USENIX Security Symposium, 1525-1542.  
    https://www.usenix.org/conference/usenixsecurity24/presentation/yang-limin

[9] Tilbury, J., & Flowerday, S. (2024). Automation bias and complacency in security operation centers. Computers, 13(7), 165.  
    https://doi.org/10.3390/computers13070165

[10] Rieger, M., Shah, A., Alam, A., & Hossain, M. J. (2026). Possibilities and limitations of using large language models (LLMs) for alert classification and prioritisation in security operations centers (SOCs). Expert Systems with Applications, 331, 133194.  
    https://doi.org/10.1016/j.eswa.2026.133194

[11] Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1). National Institute of Standards and Technology.  
    https://doi.org/10.6028/NIST.AI.600-1

[12] Loft, S., Bhaskara, A., Lock, B. A., Skinner, M., Brooks, J., Li, R., & Bell, J. (2023). The impact of transparency and decision risk on human-automation teaming outcomes. Human Factors, 65(5), 846-861. (First published online 2021.)  
    https://doi.org/10.1177/00187208211033445

[13] Wang, X., Yang, X., Liang, X., Zhang, X., Zhang, W., & Gong, X. (2024). Combating alert fatigue with AlertPro: Context-aware alert prioritization using reinforcement learning for multi-step attack detection. Computers & Security, 137, 103583.  
    https://doi.org/10.1016/j.cose.2023.103583

## Scope note

This is an independent literature-based synthesis, not a peer-reviewed journal article, a registered systematic review, or an original empirical study. It should be described accurately in a CV or portfolio as an independent research paper / literature review, not as a published or peer-reviewed study.
