# MCT Renewal Assessment: Pattern, Scenarios and Preparation (2026–2027)

> **Unofficial training notes.** This guide supplements the repository's existing [renewal preparation overview](../README.md). It is not an official Microsoft or Pearson examination paper, and the practice items are original. Check your individual MCT Portal instructions and the [MCT Renewal Assessment Information Guide](https://aka.ms/MCT_Renewal_Assessment) for binding rules.

## 1. Renewal pathway and eligibility

- Current Microsoft Learn [renewal guidance](https://learn.microsoft.com/en-us/credentials/certifications/mct-renewal-reinstatement) specifies **six training deliveries recorded in Metrics That Matter (MTM)** for the 2026 renewal cycle ending May 31, 2027. Custom and private courses can be logged.
- The **alternative assessment pathway** appears in the MCT renewal communications and assessment guide referenced by this repository. Its availability and terms must be checked in *your* portal before making the selection.
- The repository's earlier notes, prepared from the renewal form and assessment guide, describe **assessment opt-in as irreversible**. Do not select the option until you have reviewed the notice.
- Renewal is distinct from *reinstatement* after membership lapses, and neither is the ordinary AZ-104/AZ-305/AZ-400 certification renewal exam.
- Annual membership renewal additionally depends on an active qualifying certification, acceptance of the agreement and applicable fee. Verify the current qualifying-certification requirements in your portal.

## 2. Assessment format: source attribution matters

The **existing MCT Renewal Assessment Information Guide-based notes** in this repository report the following format. These details are **not independently described on the public Microsoft Learn renewal requirements page**; the personalized assessment invitation and official assessment guide take precedence.

| Parameter | Reported in the repository's assessment-guide notes |
|---|---|
| Delivery platform | Yoodli, accessed through **My Learning** |
| Total structure | **10 sequential modules** |
| Estimated duration | **45–90 minutes**, self-paced |
| Component 1 | **Program Agreement Quiz** |
| Component 2 | **AI-moderated instructional teach-back** |
| Quiz passing benchmark | **70%** according to existing guide-derived notes |
| Teach-back benchmark | **70%** according to existing guide-derived notes |
| Quiz attempts | **One counted attempt** according to existing guide-derived notes |
| Teach-back attempts | **Best of first two attempts** according to existing guide-derived notes |
| Full retake | No full assessment retake stated in existing notes |
| Results | Up to **72 business hours** according to existing notes |
| Exact question count / quiz timer | **Not established by the reviewed public Microsoft Learn page** |
| Specific teach-back topic | Follow the assigned slides, prompt and rubric |

**Do not confuse** the two-part subject structure with the 10 sequential platform modules. Review the official guide and current assignment before beginning.

## 3. Component 1 — Program Agreement Quiz

### Topics to study
1. Current [MCT Program Agreement](https://aka.ms/MCT_Terms): duties, eligibility and annual renewal.
2. Microsoft intellectual property and redistribution restrictions for licensed courseware.
3. Certification exam confidentiality and prohibition on exam dumps.
4. Correct use of MCT title, program benefits and branded materials.
5. Trainer professional conduct, ethics, accessibility and respect.
6. Course delivery obligations and student learning outcomes.
7. MTM training-delivery reporting where applicable.
8. Official courseware, Learning Download Center, Training Services Partners and licensing boundaries.
9. Security, privacy and responsible handling of learner data.
10. When to contact Microsoft MCT support or request clarification.

### Original, illustrative practice questions

**Q1. A learner asks you to send actual certification exam questions. What is the best response?**

A. Share them privately after training.  
B. Decline and recommend authorized Microsoft study resources.  
C. Upload them to a private repository.  
D. Share them after the learner signs an NDA.

**Answer: B.** Protect exam confidentiality and assessment integrity.

**Q2. Can an MCT publish restricted Microsoft courseware in a public GitHub repository without permission?**

A. Yes, if the repository is educational.  
B. Yes, when citing Microsoft.  
C. No, not without licensing authorization.  
D. Yes, for MCT-only teaching.

**Answer: C.** Courseware use and distribution depend on the terms of the specific material.

**Q3. Under the standard 2026 MTM renewal route, how many qualifying training deliveries does Microsoft Learn specify?**

A. 2  
B. 4  
C. 6  
D. 12

**Answer: C.** Six deliveries are specified for the relevant renewal cycle.

See the repository's [20-question quiz](../practice/program-agreement-quiz.md) and [answer key](../practice/answer-key.md) for more original exercises.

## 4. Component 2 — AI-assisted instructional skills / teach-back

The teach-back evaluates *instructional delivery*, not simply the ability to recite technical facts. Practice delivering a structured lesson that illustrates all of the following:

| Instructional competency | Observable trainer behavior |
|---|---|
| Objective setting | State what learners will be able to do by the end |
| Audience adaptation | Explain concepts in beginner-friendly terms |
| Correctness | Use accurate definitions and meaningful examples |
| Structure | Introduction → demonstration → learner practice → recap |
| Communication | Clear speech, appropriate pace, minimal filler |
| Engagement | Ask questions, invite predictions and validate comprehension |
| Inclusive delivery | Explain jargon and support differing skill levels |
| Troubleshooting | Stay calm if demonstrations fail and explain a recovery plan |
| Professionalism | Respect learners, acknowledge unknowns, avoid overclaiming |
| Learning checks | Ask learners to complete or explain a concrete task |

**Important:** These competencies and scenarios are *preparation exercises*, not a claim that each will appear as a specific AI prompt.

### Practice classroom scenarios

| Situation | Suggested response |
|---|---|
| Beginner cannot understand Azure Virtual Network | Use a private-network analogy, define subnet and demonstrate with a diagram |
| Experienced and beginner learners attend the same class | Provide the essential exercise and optional extension |
| Demo deployment fails during training | Explain the error, troubleshoot visibly, use backup screenshots or a prepared environment |
| Student asks a question you cannot answer | Say what you know, verify from the official docs, follow up |
| Learner appears disengaged | Ask an approachable diagnostic question and run a short hands-on activity |
| Virtual classroom has low participation | Use chat, a poll or a short question with an explicit response time |
| Learner asks for prohibited exam material | Decline and direct them to approved study resources |
| A lab is taking longer than planned | Prioritize learning objectives, share a reproducible follow-up exercise |
| Sensitive learner details appear on screen | Stop sharing, remove the exposure and follow applicable privacy procedures |
| Class ends | Recap objectives, check understanding and give next steps |

### Example teach-back: Azure Virtual Network (practice only)

**Learning objective:** “After this lesson, learners can describe a VNet and subnet and explain why network security rules matter.”

1. **Introduction:** “An Azure Virtual Network is a logically isolated network in Azure for connecting and securing cloud resources.”
2. **Analogy:** “Think of a VNet as a private building and subnets as different floors for web, app and data workloads.”
3. **Demonstration:** Show a VNet address space and two nonoverlapping subnet CIDR ranges; describe where NSGs apply.
4. **Check:** Ask, “Why must subnet address ranges be within the VNet address range and not overlap?”
5. **Hands-on:** Invite learners to create a test VNet and subnet using their approved lab environment.
6. **Wrap-up:** Repeat the objective and identify the next topic: routing and NSGs.

**Practice instructor script (short):**

> “Today we will learn what an Azure Virtual Network is, why we create subnets, and how this helps secure workloads. A VNet gives our Azure resources a private logical network. For example, a web tier and database tier can use separate subnets to help organize traffic and apply controls. Let me show you a small diagram, then we will review the configuration together. Finally, I will ask you to explain where you would place a web server and a database.”

Use the official [teach-back slides](https://aka.ms/Teachback-Slides), [rubric](https://aka.ms/MCT-Rubric) and [Yoodli job aid](https://aka.ms/Yoodli_Job_Aid) for the real assignment. Also see the [teach-back guide](../teachback/teachback-guide.md), [Azure VM demo](../teachback/azure-vm-demo.md), and [Docker demo](../teachback/docker-demo.md).

## 5. Suggested preparation plan

| Session | Activity | Output |
|---|---|---|
| 1 | Read the current MCT Program Agreement | One-page policy notes |
| 2 | Review assessment guide, Yoodli job aid and rubric | Exam-flow checklist |
| 3 | Complete original Program Agreement practice questions | Identify topics to review |
| 4 | Prepare a short, beginner-friendly technical teach-back | Lesson objective, diagram, demo |
| 5 | Rehearse recording with a timer and the published rubric | Self-assessment and refinements |
| 6 | Verify portal instructions, prerequisites and technical setup | Ready-to-start checklist |

### Before starting

- [ ] Confirm your membership's actual expiration date in Microsoft Learn.
- [ ] Check that you have an active MCT-qualifying credential as currently required.
- [ ] Compare logged MTM sessions against the alternative assessment pathway.
- [ ] Understand whether assessment opt-in can be reversed.
- [ ] Review all official documentation linked below.
- [ ] Test your camera, microphone, browser and stable network, if needed by the assignment.
- [ ] Be ready to demonstrate a concise lesson without reading everything verbatim.
- [ ] Do not rely on AI-generated or third-party exam dumps.

## 6. Renewal workflow

```mermaid
flowchart TD
    A[Check current MCT eligibility and expiry] --> B[Open MCT Portal and renewal application]
    B --> C{Available renewal pathway}
    C -->|Standard 2026 cycle| D[Record six eligible MTM deliveries]
    C -->|Assessment option shown in portal| E[Review terms and choose assessment]
    E --> F[Receive / open assessment assignment]
    F --> G[Program Agreement quiz]
    G --> H[Instructional teach-back]
    D --> I[Portal checks / renewal conditions]
    H --> I
    I --> J[Complete applicable fee and confirm status]
```

The chart illustrates potential pathways; exact sequence, conditions and availability are governed by your current MCT Portal application.

## 7. Official sources and verification

- [Microsoft Learn: MCT Renewal and Reinstatement](https://learn.microsoft.com/en-us/credentials/certifications/mct-renewal-reinstatement) — public 2026 renewal requirements.
- [Microsoft Learn: MCT certification](https://learn.microsoft.com/en-us/credentials/certifications/mct-certification) — membership background.
- [MCT Portal](https://aka.ms/mctportal) — individual renewal application and support.
- [MCT Renewal Assessment Information Guide](https://aka.ms/MCT_Renewal_Assessment) — consult this official guide for platform format and grading rules.
- [MCT Program Agreement](https://aka.ms/MCT_Terms) — binding program terms.
- [Teach-back slides](https://aka.ms/Teachback-Slides) and [rubric](https://aka.ms/MCT-Rubric) — assessment preparation.
- [Yoodli job aid](https://aka.ms/Yoodli_Job_Aid) — technical guidance.
- **MCT support:** mctprog@microsoft.com.

**Source note (December 2026):** The public Microsoft Learn renewal page confirms the six-MTM-delivery pathway, but it does **not** publish the exact assessment module count, grade thresholds or attempt policy. The repository's existing guide-derived notes provide those details; validate against the current official guide or your invitation. The Microsoft Learn reinstatement instructional-skills assessment is a separate process and should not be treated as proof of the alternative renewal assessment format.

---
Prepared for technical-trainer practice by [Atul Kamble](https://github.com/atulkamble). No official question bank or confidential assessment content is included.

## Pearson MCT Portal — renewal application instructions (December 2026)

Source: member-supplied renewal form, paraphrased; applies to MCTs expiring October 1, 2026–May 31, 2027.

1. Open [MCT Portal](https://aka.ms/mctportal) → **MCT Subscription → Request Renewal**.
2. Complete all three form stages: **Personal Information → Renewal Details → Confirmation**. Review salutation, name, pronouns, registered email, country and timezone as applicable; submit the entire application.
3. Teach six training sessions and log them in MTM using the same MCT email used to sign in to the portal. Custom courses may count. See [MTM User Guide](https://aka.ms/MTM_User_Guide).
4. MTM data syncs biweekly; allow up to 14 days for newly logged classes to reflect in eligibility. To check the count, select your name at the top right → **My Profile**.
5. If you do not meet the six-session requirement, the alternative [MCT Renewal Assessment](https://aka.ms/MCT_Renewal_Assessment) becomes available upon completion of the renewal application. **Choosing the assessment is irreversible: you cannot return to the six-session pathway.**
6. Pay the annual renewal fee and verify renewal status.

**Microsoft full-time employees (FTEs):** The above process does not apply; consult [MCT4FTE](https://aka.ms/MCT4FTE) for separate requirements.

**Portal navigation:** MCT Subscription (Pay Subscription, Request Renewal, Alumni Request); Benefits (MCT Lounge, VS Subscription, Learning Download Center, Lab Access); Support (Contact Support Team).

**Pearson portal support:** [mctpvsupport@pearson.com](mailto:mctpvsupport@pearson.com).

Personal form values are intentionally omitted from this public repository. The current authenticated portal instructions take precedence.
