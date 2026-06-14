# The Accountability Gap: Why Japan's AI Products Ship Without Safety Certification

**Hiroki Tamba**
Independent Researcher, Tamba Research Academy
ORCID: [0009-0004-7635-0741](https://orcid.org/0009-0004-7635-0741)

**Addressed to:** UK AI Safety Institute (UK AISI) and NIST AI Safety Division

**Date:** June 2026

---

## 1. Executive Summary

Japan has no government agency with the legal authority to approve, certify, or prohibit general-purpose AI products. The Japan AI Safety Institute (Japan-AISI), established under the Information-technology Promotion Agency (IPA), is an advisory and evaluation body with no regulatory mandate. The AI Business Guidelines, jointly issued by the Ministry of Economy, Trade and Industry (METI) and the Ministry of Internal Affairs and Communications (MIC) in April 2024 and revised to v1.2 in March 2026, are non-binding soft law with no penalties for non-compliance. The AI Promotion Act, enacted to establish a basic plan for AI research and development, contains no penalty provisions and no certification requirements.

As a consequence, every general-purpose AI product currently deployed in the Japanese market—including commercial products built on OpenAI's ChatGPT and Anthropic's Claude, as well as domestic AI systems such as Fujitsu's medical AI offerings—ships without safety certification from any Japanese authority. Medical AI devices may be reviewed under PMDA's Software as a Medical Device (SaMD) pathway via the Pharmaceuticals and Medical Devices Act (薬機法), but this covers only a narrow class of AI applications. The vast majority of AI products fall outside any regulatory scope.

This paper maps the structural gap and its implications for international partners investing in Japan's AI ecosystem.

## 2. The Regulatory Vacuum

### Japan-AISI: Advisory, Not Regulatory

Japan-AISI was established in February 2024 as a center within IPA, itself an independent administrative agency under METI. Its mandate encompasses: (1) research on AI safety evaluation methodologies, (2) development of guidelines and best practices, (3) coordination with international counterparts including UK AISI and NIST, and (4) provision of technical advice to government bodies.[^1]

Critically, Japan-AISI has no legal authority to approve or reject AI products, issue binding safety requirements, impose penalties, or compel AI developers to submit to evaluation. Its role is structurally analogous to a research institute, not a regulatory agency.

### AI Business Guidelines: Soft Law Without Teeth

The AI Business Guidelines (AI事業者ガイドライン), first published in April 2024 and revised to version 1.2 in March 2026, articulate principles for AI developers, providers, and users.[^2] However, compliance is entirely voluntary. There are no reporting requirements, no audit mechanisms, and no sanctions for non-compliance. The guidelines function as a reference document, not a regulatory instrument.

### AI Promotion Act: Research Mandate, Not Regulation

The AI Promotion Act (AI推進法) establishes a framework for formulating a basic plan for AI research and development promotion. It does not create a licensing or certification regime for AI products, nor does it grant any agency the power to restrict market access for non-compliant AI systems. The Act contains no penalty provisions.

### The Medical Exception

Japan's Pharmaceuticals and Medical Devices Agency (PMDA) can evaluate AI systems classified as Software as a Medical Device (SaMD) under the Pharmaceuticals and Medical Devices Act. This pathway is functional but narrow—it covers AI used in diagnosis, treatment planning, and medical imaging, not general-purpose language models, recommendation systems, or autonomous agents deployed across sectors.

### International Contrast

The gap becomes visible against peer frameworks:

- **EU AI Act**: Scheduled for full application in August 2026, establishes a risk-based classification with binding requirements, conformity assessments, and penalties up to €35 million or 7% of global revenue.[^3]
- **UK AISI**: Conducts pre-deployment evaluations of frontier models and publishes evaluation frameworks, operating within a broader pro-innovation regulatory strategy.
- **NIST AI RMF**: Provides a voluntary but technically rigorous risk management framework, with the AI Safety Institute (US AISI) conducting evaluations under Executive Order 14110.

Japan's framework is not merely less prescriptive than the EU's—it lacks the basic institutional machinery (certification authority, binding standards, enforcement mechanism) that would make regulation possible even if political will existed.

## 3. Fragility of the Evaluation Infrastructure

Even Japan-AISI's advisory function depends on the reliability of its evaluation tools. Examination of one such tool reveals structural weaknesses.

### aisev: Japan-AISI's Public Evaluation Platform

Japan-AISI maintains `aisev`, an open-source evaluation environment published on GitHub.[^4] The tool implements a multi-criteria evaluation framework covering ten assessment dimensions. However, the grader components that score model outputs do not enforce deterministic inference parameters.

### Empirical Evidence of Non-Reproducibility

In a controlled reproduction study, the author tested aisev's grader outputs under fixed conditions (temperature=0, identical prompts, same model). Of seven evaluation items tested, two exhibited verdict flips—the grader returned different pass/fail determinations across runs on identical inputs.[^5]

This non-determinism is not a minor technical detail. If the evaluation infrastructure itself cannot produce reproducible results, it cannot serve as the foundation for any future regulatory framework, whether binding or advisory. An evaluation that returns different verdicts on the same input on different days provides no basis for compliance determination.

### Institutional Non-Response

The author filed these findings as GitHub issue #25 on the aisev repository on June 1, 2026, accompanied by the full empirical dataset deposited with a DOI.[^6] As of June 14, 2026—two weeks after submission—the issue has received no response from Japan-AISI maintainers.

The non-response is itself informative. It suggests either insufficient staffing to monitor the evaluation tool's public repository, or an institutional culture that does not prioritize external feedback on evaluation reliability. Either interpretation raises concerns about the institution's readiness to serve as a governance counterpart in international safety partnerships.

## 4. The Asymmetry: Investment Without Governance

On June 13, 2026, UK Prime Minister Keir Starmer and Japanese Minister for Economic Security Sanae Takaichi announced a UK-Japan technology partnership valued at £18 billion ($24 billion), encompassing AI, semiconductors, quantum computing, and dual-use defense technologies.[^7]

This investment is substantial and strategically significant. It also creates an asymmetry: the UK side of the partnership has a functioning AI safety evaluation infrastructure (UK AISI), an evolving regulatory strategy, and institutional capacity to assess frontier AI risks. The Japanese side has an advisory institute without regulatory authority, non-binding guidelines, and—as documented above—evaluation tooling with unresolved reproducibility issues.

The governance gap does not scale linearly with investment. As commercial deployment accelerates under partnership frameworks, the consequences of ungoverned AI deployment compound: more products in market, more users exposed, more sectors dependent on systems that no Japanese authority has evaluated or certified. The partnership amplifies the footprint of the gap.

## 5. Recommendations

### For UK AISI

1. **Assess counterpart capacity realistically.** When engaging Japan-AISI in bilateral safety governance, account for the fact that Japan-AISI currently has no legal authority to implement binding safety requirements. Joint evaluation exercises are valuable, but they do not translate into market governance on the Japanese side.

2. **Establish reproducibility as a baseline.** Grader determinism—the requirement that evaluation tools produce consistent results on identical inputs—should be established as a minimum standard for any evaluation framework used in international safety cooperation. The findings on aisev's non-determinism[^5] provide a concrete case for this standard.

3. **Open channels for independent input.** When institutional counterparts are unresponsive to external findings (as documented with aisev issue #25), alternative channels for independent researchers and civil society to contribute safety-relevant evidence should exist. The author's prior contribution to UK AISI's Inspect framework[^8] demonstrates that such channels can function productively.

### For NIST AI Safety

1. **Include governance capacity in country assessments.** NIST's international engagement on AI safety standards should incorporate assessment of whether partner countries have the institutional capacity to implement standards domestically, not merely the willingness to endorse them.

2. **Promote deterministic evaluation as a technical standard.** The non-determinism documented in aisev's graders is likely not unique to Japan-AISI's tooling. NIST is well-positioned to establish deterministic evaluation as a technical requirement in AI safety assessment frameworks globally.

### For Both

3. **Distinguish advisory capacity from regulatory authority.** Japan-AISI's existence should not be taken as evidence that Japan has a functioning AI safety governance regime. The distinction between an advisory research body and a regulatory authority with enforcement power is fundamental to accurate assessment of international AI governance landscapes.

---

## Notes

[^1]: Japan AI Safety Institute. Official website. https://aisi.go.jp/

[^2]: Ministry of Economy, Trade and Industry (METI) and Ministry of Internal Affairs and Communications (MIC). "AI Business Guidelines" (AI事業者ガイドライン), v1.2, March 2026.

[^3]: Tamba, H. (2026). "Adaptive over Static: Why Article 6 Classification Risks Ageing Before It Applies." Zenodo. https://doi.org/10.5281/zenodo.20605168

[^4]: Japan-AISI. aisev: AI Safety Evaluation Environment. GitHub. https://github.com/Japan-AISI/aisev

[^5]: Tamba, H. (2026). "Nondeterminism in LLM-as-Judge Evaluation: A Reproduction Study with Controlled Temperature Settings." Zenodo. https://doi.org/10.5281/zenodo.20581782

[^6]: Tamba, H. (2026). "Grader non-determinism in aisev evaluation." GitHub issue #25. https://github.com/Japan-AISI/aisev/issues/25

[^7]: Reuters. UK-Japan Technology Partnership announcement, June 13, 2026.

[^8]: Tamba, H. (2026). Contribution to UKGovernmentBEIS/inspect_ai, pull request #4170 (merged).
