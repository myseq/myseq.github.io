---
title: "62 Months on CISA KEV"
date: 2027-01-01T16:04:36+08:00
tags: [ "cisa", "kev", "vulnmgmt" ]
categories: [ "Posts"  ]
summary: "CISA KEV Trends: Is AI Accelerating Cyberattacks?"
series: [ "CISA_KEV" ]
series_order: 10
draft: true
---
{{< lead >}}
*There has been a significant increase in vulnerabilities added to CISA's Known Exploited Vulnerabilities (KEV) catalog.*
{{< /lead >}}

CISA KEV Trends (2024–2026): Is AI Accelerating Cyberattacks?

Yes, there has been a significant ***increase*** in vulnerabilities added to CISA's Known Exploited Vulnerabilities (KEV) catalog, particularly in 2026.

And this coincides with the increasing use of artificial intelligence in offensive cybersecurity.

Let's dive into some numbers.

## What are The numbers?

According to CISA's catalog data, the number of newly added vulnerabilities has increased substantially.

| Year | New KEV entries | Year-over-year change | Known_Ransomeware_Use |
| :--- | :-------------- | :-------------------- | :-------------------- |
| 2021 | 311 | 1st year | 84 |
| 2022 | 555 | 2nd year | 132 |
| 2023 | 187 | Baseline | 44 |
| 2024 | 186 | -0.5% | 44 |
| 2025 | 245 | +31.7% | 32 |
| 2026* | 377 | +53.9% | 30 |

> Note that the 2026 figures are through December 18, 2026.

What stands out?

We take 2023 as the baseline.

 - **2024**: Relatively stable, with 186 additions.
 - **2025**: Increased to 245, representing approximately *32% growth*.
 - **2026**: Jumped to 377, representing approximately *54% growth*.

From 2024 to 2026, annual KEV additions have more than **doubled** (+103%).

This is a substantial change.

One important limitation: **KEV additions are not the same as newly exploited vulnerabilities**.

## Who Responsible?

Is AI responsible for the increase?

There is growing evidence that AI is accelerating offensive cybersecurity operations.

Google Threat Intelligence Group published a particularly interesting analysis in September 2026.

Its findings included:

| Measurement | 2025 | 2026 |
| :---------- | :--- | :--- |
| Average vulnerabilities observed as exploited per month | 10.5 | 18 |
| Average zero-day vulnerabilities exploited per month | 8 | 11 |

*2026 averages cover January through August.* 
*These are Google's tracked exploitation figures, not CISA KEV additions.*

Google also reported that:

 - Vulnerability disclosures increased substantially.
 - AI-assisted discovery was identifying more consequential vulnerabilities.
 - AI was contributing to faster vulnerability research and exploitation workflows.

Source from Google: [Vulnerability Discovery and Exploitation Trends in the AI Era](https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era).

## How It (AI) Changes?

How AI changes offensive operations?

Previously, attackers often needed significant technical expertise and manual effort to:

 - Discover vulnerable applications.
 - Analyze vulnerabilities.
 - Develop working exploits.
 - Identify vulnerable targets.
 - Execute attacks.

AI can now assist with several of these activities, reducing the time and expertise required.

With the help from AI agent, most of the manual efforts are now ***automated***.

Google also reported in May 2026 that it had identified a threat actor using a zero-day exploit believed to have been developed with AI.

{{< alert >}}
*AI is becoming an important force multiplier, but the available KEV statistics cannot establish how much of the increase was caused by AI.*
{{< /alert >}}

Other contributing factors could include improved exploitation detection, changes in reporting, and greater attacker automation unrelated to AI.

## So What?

So, what are the concerns with the KEV growth?

From a security architecture perspective, we need to pay attention to 3 developments.

### Exploitation speed

The time between vulnerability disclosure and exploitation may be shrinking.

This is also inline with what was discussed earlier on Known [Ransomware Campaign](/posts/knownransomeware/).

{{< article link="/posts/knownransomeware/" >}}

This means traditional patching cycles, such as monthly vulnerability remediation, could become increasingly inadequate for exposed systems.

### Attack scalability

AI-assisted tools can help attackers investigate more vulnerabilities and targets with less manual effort.

This creates additional pressure on organizations that have large, poorly maintained technology inventories.

### Exploitation of older vulnerabilities

AI does not necessarily need to discover new vulnerabilities to increase risk.

Attackers can use automation to identify and exploit existing weaknesses across many systems.

This is especially concerning when organizations have known vulnerabilities that remain unresolved for months.

## How About VulnMgmt?

What this means for vulnerability management?

We believe this trend strengthens the case for *moving beyond* traditional severity-based vulnerability management.

We need new measurements for Vulnerability Management.

| Measurement | What it tells us |
| :---------- | :--------------- |
| KEV growth | Whether more vulnerabilities are being confirmed as exploited |
| Time to exploitation | How quickly attackers are acting |
| EPSS trends | How exploitation likelihood is changing |
| Remediation exposure | How long critical business systems remain vulnerable |


## Key Takeaways

The KEV data shows a clear **acceleration in 2025 and 2026**, while independent threat research confirms that AI is increasingly involved in offensive operations.

Summary:

 - **Confirmed**: KEV additions more than doubled between 2024 and 2026.
 - **Confirmed**: Attackers are increasingly using AI for vulnerability research and exploitation.
 - **Not established** (yet): AI caused the doubling of KEV additions.
 - **Likely implication**: Defenders face increasing pressure to identify and remediate exploitable vulnerabilities faster.

## Links 

 - GitHub, [CISA-KEV datasets](https://github.com/datasets/cisa-kev)

