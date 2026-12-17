---
title: "The Korean government's B300 GPU support program"
description: "I checked the original call notices to see under which program and in what units the Ministry of Science and ICT hands out B300 servers to industry, academia and research institutes, and wrote down what a university cloud computing lab would need to prepare to apply"
date: 2026-12-04T18:00:00+09:00
tags: ["gpu", "b300", "national ai computing", "advanced gpu utilization support program", "nipa", "kait", "research infrastructure"]
toc: true
---

I heard that B300 GPU servers had been allocated so that each institution taking part in a government-funded project could use them. The news articles alone did not tell me which program this was or on what basis the servers are divided, so I downloaded the original call notices and read them. The notices are posted on the National AI Computing Resource Support Portal (<https://aiinfrahub.kr>) only as Hangul (HWP) files. The screenshots in this post were taken from a conversion of those HWP files, so the fonts and line breaks differ slightly from the originals.

## 1. The big picture: the GPUs the government secured

On June 8, 2026, the Ministry of Science and ICT (MSIT) selected Naver Cloud, Samsung SDS and Elice Group as the operators that procure, build and run advanced GPUs. The budget is about KRW 2.08 trillion.

| Operator | Vera Rubin | B300 |
|---|---|---|
| Naver Cloud | 1,008 | 3,112 |
| Samsung SDS | 1,008 | 2,016 |
| Elice Group | 0 | 2,560 |
| Total | 2,016 | 7,688 |

Of these, 2,016 Vera Rubin GPUs and 4,360 B300 GPUs are the government's share. They go to sovereign AI foundation models, national AI projects, and AI research in industry, academia and research institutes. The operators use the remaining 3,328 B300 GPUs for their own cloud services. It was reported that B300 service starts within the year, operator by operator as each finishes its build-out, and that Vera Rubin will be provided from the first half of 2027.

The channel through which industry, academia and research institutes can apply directly is the Advanced GPU Utilization Support Program (첨단 GPU 활용 지원 사업). MSIT and the National IT Industry Promotion Agency (NIPA) issue the calls, and the Korea Association for ICT Promotion (KAIT) acts as the operating agency.

## 2. Two rounds of B300 beta service

The B300 GPUs secured in 2026 are not in regular service yet, and they were handed out in two rounds of beta service.

| | Round 1 | Round 2 |
|---|---|---|
| Notice | MSIT Notice No. 2026-1036 (October 23) | No. 2026-1106 (November 19) |
| Scale | 60 B300 servers (480 GPUs) | 62 servers (496 GPUs) |
| Tracks | No split | Industry 44 servers (352 GPUs), academia and research 18 servers (144 GPUs) |
| Allocation unit | 1 to 4 servers | 2 to 8 servers per track |
| Beta period | October 30 to December 11 (43 days) | December 1 to December 21 (21 days) |
| Application deadline | October 28, 15:00 | November 24, 15:00 |

![Support scale and eligible applicants in the round 2 beta notice](img/01-b300-beta-scale.jpg "Page 1 of the round 2 beta service notice. One server has 8 B300 GPUs, and the academia and research track has 18 servers. Source: Ministry of Science and ICT Notice No. 2026-1106")

The conditions written in both notices are as follows.

- Eligible applicants are industry (small and medium-sized companies, startups and the like), academia (universities, graduate schools, industry-academic cooperation foundations, university hospitals) and research (national and public research institutes, government-funded research institutes).
- The user co-payment is waived in full. In return, users must respond to ad hoc surveys from the managing agency and the cloud company.
- Evaluation is a document review of a single project summary. Innovativeness 40 points, GPU resource utilization plan 30 points, expected impact 30 points. Among those scoring 70 or higher, allocation goes in order of score.
- The application is made on the portal with the principal investigator's email, and the result also comes to that email.
- Resources are reclaimed immediately on the beta end date. The user institution must back up its data separately.
- Taking part in the beta has no bearing on selection for the main service.

The servers are not moved to the institution. They are used through remote access to a cloud. The provider is announced separately after selection, and the user cannot choose it.

## 3. Rules of the main program (rolling call for industry, academia and research)

There is no notice for regular B300 service yet. The rolling call notice for H200 and B200 for industry, academia and research issued on March 31, 2026 (No. 2026-0395) shows the current rules in the most detail. I think the 2027 B300 notice is likely to follow this framework, but that is not confirmed.

![Eligibility requirements and scope of support](img/02-lab-one-project.jpg "For universities, one project per lab (professor). For B200, 2 to 16 servers, and idle resources are redistributed to users with a utilization rate of 70% or higher. Source: user rolling call notice of the Advanced GPU Utilization Support Program (for industry, academia and research)")

- The application unit is one project per lab (professor) for a university, and one per research department for a research institute.
- Each project applies for only one of H200 and B200. Depending on the evaluation, it can be changed to the other model with a similar amount of compute (for example, an application for 4 H200 servers → 2 B200 servers).
- For 4 or more B200 servers (32 GPUs), an on-site presentation is added after the document review when needed.
- The support period runs from the agreement date to December 31 at the latest, with a minimum of 1 month, and the allocation is fixed.
- The evaluation criteria differ from the beta. Technical and social impact 40 points, contribution to the AI ecosystem 30 points, and capability, readiness and feasibility 30 points.

![Operating model and user co-payment](img/03-academia-free.jpg "Industry pays KRW 6.4 million per month for one B200 server, and academia and research pay nothing. They must publish their results, however. Source: the same notice")

Academia and research pay nothing, but they must publish the research results produced with the resources they received. Industry pays KRW 3.2 million per month for one H200 server and KRW 6.4 million per month for one B200 server.

![Exclusion of duplicate support](img/04-duplicate-exclusion.jpg "As of the agreement date, you cannot apply if you have been selected for a similar GPU support program or are carrying out a government-funded project that includes GPU build-out or usage costs. Source: the participation restrictions section of the same program's call guide")

Among the participation restrictions, the easiest one to run into is duplicate support. If either of the following applies as of the agreement date, you do not receive support.

1. You have already been selected for a similar GPU support program. The examples listed are the high-performance computing support program, the AI research computing project, the Gwangju AI data center, the sovereign and specialized foundation model projects, and national projects.
2. You are carrying out a government-funded project (R&D or non-R&D) whose budget includes GPU build-out or usage costs.

Other things that must be observed.

- The resources must not be used to operate a commercial AI service or for inference. Only research and development, technology validation and model training are allowed.
- If utilization falls short of the plan or the resources are used for other purposes, they can be reclaimed and later participation can be restricted.
- There is an interim check at the 50% point of the agreement period, and a final report is due within 1 month after the end. For 5 years after that, there is an outcome survey every year.
- Additional resources such as storage are paid for separately by the user.

## 4. Another channel: the AI research computing support project

The 2026 AI Research Computing Support Project (2026년 AI 연구용 컴퓨팅 지원 프로젝트), run by MSIT and the Institute of Information & Communications Technology Planning & Evaluation (IITP), also gives H100 and B300 clusters to universities and government-funded research institutes. Samsung SDS is the first-priority provider, and service runs from July 20, 2026 to March 2027. The program is worth about KRW 15.3 billion. I could not find the original notice for this one, so I have not verified the application unit or the allocation sizes. This program is in the duplicate support list above, so you can receive only one of the two.

I did not find a notice that exactly matches the phrase I first heard, "allocated to each institution taking part in a government-funded project." What the official documents confirm is application per project (lab) and allocation in order of evaluation score. If a particular government-funded project did divide GPUs among its participating institutions, that may have been decided within that project's agreement, and you would have to look at the announcements from the project lead.

## 5. If a university cloud computing lab were to apply

Suppose a cloud computing and systems lab at the University of Seoul wants to get B300 through this program. Here is what to prepare, as I read it from the notices.

### Timing

- The 2026 share is gone. The round 2 beta is reclaimed on December 21, and applications to the rolling call for industry, academia and research closed on November 30. The portal says the rolling call has ended because all resources have been allocated.
- NIPA has said it will reflect the beta feedback and run regular support in 2027. The 2026 regular notices came out in mid-March (industry) and late March (industry, academia and research), so in 2027 they may also come out in the first quarter. Check the portal's notice list from January.
- The beta notice gave 6 days from notice to deadline. It is hard to make that unless the project summary is written in advance.

### Check eligibility first

- The application is one per lab, in the professor's name. The principal investigator's email must be the professor's.
- If the budget of a government-funded project the lab is carrying out includes GPU build-out or usage costs, the lab cannot apply. Look at the budget items in the project agreement first.
- If the lab is already receiving IITP AI research computing support, this one is not available. The lab has to pick whichever fits its schedule and scale.

### What to submit as the project

In the evaluation, innovativeness (or impact) at 40 points and the utilization plan at 30 points carry the most weight. For a cloud computing lab, submitting "a systems problem that can only be measured with a large GPU cluster" rather than "we train a model" fits the lab's strengths better.

- Research that measures and reduces network bottlenecks in multi-node distributed training and inference. Inter-node communication only happens with 2 or more servers (16 or more GPUs).
- Research on scheduling and isolation in cloud-native AI pipelines (model serving on Kubernetes, MLOps gateways). Operating a commercial service or providing inference is prohibited, though, so write it within the scope of experiments and validation.
- Measuring the performance cost of applying container runtime security or TEEs to GPU workloads.

### Write the utilization plan in numbers

- List GPU-hours per experiment in a table and use the total to justify the number of servers and the period. In the main program, projects with a utilization rate of 70% or higher come first in the redistribution of idle resources. Conversely, a low utilization rate is grounds for reclaiming the resources.
- Apply for about 2 servers at first. The academic beta track was in units of 2 to 8 servers, and by the B200 rules 4 or more servers come with an on-site presentation.
- Build the experiment environment as containers in advance so it can run as soon as the resources arrive. The provider cannot be chosen and the notice does not say what kind of environment (Kubernetes, Slurm and so on) is given, so it is safer not to be tied to a specific one.
- Back up checkpoints and results off the cluster every day. The beta reclaims resources right on the end date, and additional storage costs money.

### Tie the expected impact to publication

The condition for free use by academia is publishing the results, so listing papers, open source and public datasets as the expected impact makes the condition and the evaluation point the same way. The notice says that a rating of "excellent" in the results evaluation can earn preferential treatment in the next selection, so taking care of everything through the final report in the first year is the way to get an allocation the following year.

## Source documents

- [Round 2 B300 beta service notice (No. 2026-1106, HWP converted to PDF)](b300-beta-2026-11.pdf)
- [Rolling call notice for industry, academia and research (No. 2026-0395, HWP converted to PDF)](gpu-support-academia-2026-03.pdf)
- Program notices on the National AI Computing Resource Support Portal: <https://aiinfrahub.kr/project>
- Articles: [Money Today, operators selected for 9,704 GPUs](https://www.mt.co.kr/tech/2026/06/08/2026060816290529596) · [TechM, pilot supply of 480 B300 GPUs](https://www.techm.kr/news/articleView.html?idxno=156502) · [inews24, regular program planned for next year](https://m.inews24.com/v/2018888) · [Seoul Economic Daily, Samsung SDS supplies B300](https://www.sedaily.com/article/20077894)
