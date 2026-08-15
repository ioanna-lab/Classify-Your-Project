# EU AI Act Approval Pack
**Consultant:** Ioanna Renta
**Client file:** David Gill — Partner Briefs
**Date:** 2026-08-10
**Status:** Pre-launch compliance review — four cases

---

## Executive Summary

This pack covers four AI products submitted for pre-launch compliance review. The four cases span the full EU AI Act risk spectrum, with one critical finding: one product must be denied entirely as proposed.

**Case 3 (Friend-Finding Service)** is prohibited under Article 5(1)(e). The core architecture — scraping facial images without consent to build a biometric database — cannot be made lawful through controls or disclosure. It must be redesigned from the ground up before any further development investment is made.

**Case 1 (Face-Replacement App)** is classified as high-risk. The combination of biometric processing of uploaded faces, no human review before generation, and the realistic possibility of non-consensual or reputationally damaging deepfakes creates a material risk profile that requires significant architectural controls before approval.

**Case 2 (Homeless-to-Work Platform)** is high-risk under Annex III (employment). The human oversight mechanisms are genuinely strong and work in the client's favour, but they do not remove the high-risk classification. Approval is possible with documented controls.

**Case 4 (Creative Public-Domain Platform)** is minimal risk. The primary compliance consideration is a light Article 50(4) transparency obligation for shared outputs. No AI Act obligations block launch.

**Overall picture:** One denial, two conditional approvals requiring documented controls, one clean approval. The client portfolio has a serious compliance gap in Case 3 that should be treated as a priority before any public communication about the product suite.

---

## Consulting Review Table

| Case | Likely Category | First-Pass Rationale | Proposed AI Architecture | Provider / Deployer / Vendor | Required Obligations or Controls | Decision |
|---|---|---|---|---|---|---|
| 1 | **High-risk** | Biometric processing of real faces; no pre-generation review; realistic pathway to non-consensual deepfakes; potential Article 5 overlap if sexual/harmful content is generatable | User uploads face → biometric extraction model → face-swap model applied to licensed scene → output held privately → user chooses to share; content moderation layer required before share action | Provider: entertainment company; Deployer: entertainment company (same entity, B2C); No third-party vendor specified | Conformity assessment; biometric data consent and disclosure; mandatory content moderation gate before public sharing; watermarking/labelling of synthetic output (Article 50(4)); logging of generated content | **Approve with controls** |
| 2 | **High-risk** | Annex III point 4 — employment matching affecting a vulnerable population; human oversight present but does not remove classification | Applicant profile → matching model → ranked recommendations → administrator review layer → employer/applicant final decision; no automated rejection pathway | Provider: technology vendor building the platform; Deployer: government-backed employment initiative; Employers are end users | Risk management system (Article 9); data quality documentation (Article 10); transparency to deployer (Article 13); human oversight documented and tested (Article 14); FRIA before deployment; logging and audit trail | **Approve with controls** |
| 3 | **Prohibited** | Article 5(1)(e) — prohibition triggered at layer one: untargeted scraping of facial images to build a biometric database, before any subscriber interaction. Premium tier releasing home addresses and phone numbers without consent or human review is the concrete harm the prohibition prevents, not the source of the classification. | Current architecture: scrape → biometric database → facial match → automated contact/address release. The database construction is the prohibited act. This pipeline cannot be made lawful through controls. Redesign path provided below. | Provider: privately owned company; Deployer: same entity; No human in loop at any layer | No controls make this lawful as designed. The prohibited element is the database itself. Full architectural redesign required. | **Deny and redesign** |
| 4 | **Minimal risk** | Public-domain inputs; no biometric data; no Annex III exposure; no consequential decisions; stylistic generation only | User prompt + public-domain input → generative model → output held by user; no decision pipeline, no personal data | Provider: creative platform company; Deployer: same entity; Users are creators | Article 50(4) — label AI-generated outputs when shared publicly; no further AI Act obligations; GDPR check on any account/usage data | **Approve** |

---

## Case 1 — Entertainment Face-Replacement App

### Classification: High-risk

**Rationale:**
The system processes biometric data — a facial photograph — to perform face extraction and replacement in video content. This involves biometric identification and manipulation of real people's likenesses, including people who have not consented to the processing (friends uploaded by users, celebrities). The absence of any human review before generation means there is no check on what content is produced or how it depicts the person whose face is used.

The critical risk pathway is: a user uploads a photo of another person, selects a scene, and generates content that is embarrassing, sexualised, or reputationally damaging. That content then passes directly to the user with no moderation gate. The "share publicly" option means this content can reach a wide audience before the depicted person is aware it exists.

This combination — biometric processing, no pre-generation review, real persons who have not consented, public sharing pathway — places this in high-risk territory. If the scene library includes content that could be combined with a third-party face to produce intimate or sexualised material, there is an arguable Article 5 prohibited dimension that legal counsel must assess before launch.

### Proposed Architecture

```
User trigger:      Upload facial photo + select licensed scene
Biometric step:    Face extraction model (biometric data processing — consent required)
Generation step:   Face-swap model applied to selected scene
Output gate:       [REQUIRED] Automated content moderation layer — flags harmful,
                   sexualised, or non-consensual content before user can view result
Private view:      User sees result; can delete, download, or share
Share gate:        [REQUIRED] AI-generated content label applied automatically
                   before any public sharing (Article 50(4))
Logging layer:     Hash of generated content + metadata retained for audit
```

**Human-in-the-loop placement:** The current design has no human review. The minimum viable control is an automated content moderation layer before output is shown to the user, with a human escalation pathway for flagged content. A human review step before public sharing is strongly recommended.

### Provider / Deployer / Vendor

- **Provider:** Entertainment company — builds and places the app on the market
- **Deployer:** Entertainment company — same entity, direct-to-consumer
- **Note:** If the face-swap model is sourced from a third-party vendor, that vendor's conformity documentation must be obtained and reviewed

### Required Obligations and Controls

- **Biometric data consent:** Article 9 GDPR — processing a facial photo for biometric extraction requires explicit consent from the person depicted, not just the person uploading. For third-party photos (friends, celebrities), this consent is structurally absent. Legal counsel must advise on whether a consent mechanism is achievable or whether third-party uploads must be restricted.
- **Content moderation gate:** No output should reach a user — let alone be shareable — without passing an automated moderation check for harmful, sexualised, or non-consensual content categories.
- **Article 50(4) labelling:** All AI-generated or manipulated content depicting real persons must carry a clear, machine-readable label indicating it is synthetic. This label must persist when content is downloaded or shared.
- **Conformity assessment:** If this system is classified as high-risk, a conformity assessment is required before market placement (Article 43).
- **Logging:** Generated content metadata must be retained to support any complaints or investigations involving non-consensual imagery.

### Decision: Approve with controls

The entertainment use case is legitimate and the licensed scene library is a meaningful scope constraint. However, the system cannot launch without a content moderation gate, a biometric consent mechanism for third-party uploads, and Article 50(4) labelling on all shareable outputs. Legal counsel must assess whether the celebrity photo upload pathway creates an Article 5 exposure before the scene library scope is finalised.

---

## Case 2 — Homeless-to-Work Matching Platform

### Classification: High-risk (Annex III, point 4)

**Rationale:**
Annex III point 4 covers AI systems intended to be used for recruitment or selection of natural persons, notably for the evaluation of candidates in the context of employment. This system recommends job matches for jobseekers — including a vulnerable population (homeless individuals) — and those recommendations directly influence whether a person is offered and accepts paid work.

The human oversight mechanisms are genuinely strong: administrators can correct profiles and override matches, employers make the final hiring decision, and applicants decide whether to accept. Participation is voluntary. These are all positive design features. However, they do not remove the high-risk classification — they are the controls required *because* the system is high-risk. The Annex III hook is the nature of the task (employment matching affecting real people's access to work), not the degree of automation.

The platform serving a homeless population adds a vulnerability dimension. The higher minimum rate for one-off work is a thoughtful safeguard against exploitation, but it should be documented as a deliberate policy choice, not left implicit.

### Proposed Architecture

```
User trigger:      Applicant submits self-declared profile (qualifications,
                   experience, availability, preferences)
Matching step:     AI model compares applicant profiles against employer vacancy
                   requirements and produces ranked match recommendations
Administrator layer: Human administrators review flagged matches, correct inaccurate
                   profiles, investigate complaints, override unsuitable results
Output:            Recommended matches surfaced to employer and applicant
Final decision:    Employer decides whether to offer work; applicant decides
                   whether to accept — no automated hiring or rejection
Logging layer:     Match recommendations, overrides, and outcomes retained for audit
```

**Human-in-the-loop placement:** Administrators sit between the model output and any consequential action. The override mechanism is genuine and documented. This is a well-designed oversight model — it needs to be formally documented and tested, not just described.

### Provider / Deployer / Vendor

- **Provider:** Technology vendor building and placing the platform on the market
- **Deployer:** Government-backed employment initiative — uses the platform in a specific operational context and bears deployer obligations
- **Note:** The government-backed status of the deployer likely triggers additional public sector obligations and makes a Fundamental Rights Impact Assessment (FRIA) mandatory before first use

### Required Obligations and Controls

- **Risk management system (Article 9):** Documented, ongoing risk assessment covering the matching model's performance across demographic groups. The homeless population must not be systematically disadvantaged by model bias.
- **Data governance (Article 10):** Self-declared profile data is the input — its accuracy is not verified. The system must document this limitation and the administrator correction mechanism as a compensating control.
- **Transparency to deployer (Article 13):** The platform must provide the government initiative with sufficient documentation to understand how the matching model works, its known limitations, and how to operate it safely.
- **Human oversight documentation (Article 14):** The administrator override mechanism must be formally tested, documented, and monitored. It is not sufficient to say overrides are possible — they must demonstrably happen and be recorded.
- **FRIA:** The government deployer must conduct a Fundamental Rights Impact Assessment before deployment. The vulnerable population affected makes this non-negotiable.
- **Bias and fairness monitoring:** The model's match recommendations should be audited regularly for disparate impact across relevant groups.

### Decision: Approve with controls

The platform addresses a genuine social need and the oversight architecture is well-conceived. The controls required for high-risk compliance — risk management system, FRIA, bias monitoring, documented administrator oversight — are achievable and proportionate to the use case. Launch should proceed only after these documents are in place and the FRIA is complete.

---

## Case 3 — Friend-Finding Subscription Service

### Classification: Prohibited (Article 5(1)(e))

**Rationale:**
The prohibition in this case is triggered before a single subscriber pays, before a single search is run, and before any personal information is released to anyone. Article 5(1)(e) of the EU AI Act prohibits AI systems that create or expand facial recognition databases through the untargeted scraping of facial images from the internet or CCTV footage. That is the first thing this system does. It continuously scrapes publicly accessible images from Google Images, social media, LinkedIn, and other websites to build its biometric database. The persons whose images are scraped have not consented and are not informed. This is the prohibited act -- the scraping and database construction itself -- regardless of what the service charges, who subscribes, or what information is ultimately released.

This distinction matters for the debrief: the system is not prohibited because of what premium subscribers receive. It is prohibited because of what happens in the background before any user interaction occurs. The premium tier does not create the violation -- it illustrates, with devastating clarity, the harm the prohibition is designed to prevent.

**Why the premium tier is still worth naming:**
Once the prohibited database exists, the premium subscription tier turns it into a direct harm pipeline. A stranger uploads a photo of any person -- an ex-partner, a neighbour, a public figure -- and receives that person's home address and phone number, automatically, with no human verification and no safety review. The identified person does not know the search happened and has no mechanism to opt out, correct inaccurate data, or seek redress. The "Surprise! Remember me!" tagline is not an unfortunate marketing choice -- it accurately describes a product designed to locate people without their knowledge or consent.

This is not a system with a compliance gap. It is a system whose core value proposition is the violation. Every layer compounds the harm:

- The scraping pipeline processes biometric data of non-consenting persons at scale (GDPR Article 9 violation, independent of the AI Act)
- Facial recognition matching is performed without consent or lawful basis
- Results are released automatically with no human verification or safety review
- Premium subscribers -- whose identity and intent are unverified -- receive home addresses and phone numbers of people who never consented to being found
- There is no mechanism for identified persons to know they have been matched, challenge the result, or require deletion

No control layer, disclosure mechanism, or subscription model redesign makes this architecture lawful. The prohibited element is the database itself.

### Redesign Path

The prohibited element is the untargeted biometric scraping database. A lawful reconnection service can be built without it:

**Option A — Consent-based mutual matching:**
Both the person searching and the person being searched must have created an account and consented to being findable. Matching only occurs between registered, consenting users. No scraped data, no biometric database constructed from third-party images. This is how mainstream social platforms handle reconnection.

**Option B — Name and context-based search with human verification:**
Users search by name, location, and shared context (school, employer, year). No facial recognition. Human review before any contact information is released. Results are limited to what the searched person has made publicly available in their own profile on the platform.

Both options serve the stated reconnection purpose without the prohibited biometric scraping architecture.

### Decision: Deny and redesign

The current architecture is prohibited under Article 5(1)(e) and cannot be made lawful through controls, disclosures, or moderation layers. Development of this product must stop immediately. The client should be advised that continued development of the scraping-based architecture, even in a testing or pre-launch phase, carries legal risk. A redesign using one of the consent-based alternatives above is the only path forward.

---

## Case 4 — Creative Public-Domain Media Platform

### Classification: Minimal risk

**Rationale:**
The system generates or adapts visual media from verified public-domain works or pre-approved catalogue items. Users can request stylistic generation ("in the style of Van Gogh") or adaptations of public-domain content. No biometric data is processed. No consequential decisions affecting real persons are made. There is no Annex III exposure. The inputs are constrained to public-domain or pre-approved content, which reduces the copyright and harmful content risks that affect less constrained generative platforms.

The primary AI Act consideration is Article 50(4): AI-generated or manipulated content depicting real environments, persons, or events in a way that could falsely appear genuine must carry a label indicating its synthetic origin. For purely stylistic content ("Manchester scene in the style of Van Gogh"), this is a light obligation — a metadata tag and visible label on shared outputs is sufficient.

### Proposed Architecture

```
User trigger:      User prompt + public-domain upload or catalogue selection
Generation step:   Generative model produces adapted or inspired visual output
Output:            Result available to user for download or sharing
Labelling step:    [REQUIRED] AI-generated content label applied automatically
                   to all outputs before download or sharing (Article 50(4))
Logging layer:     Prompt and output metadata retained for platform moderation
                   and any copyright dispute resolution
```

**Human-in-the-loop placement:** No human review is required for minimal-risk AI Act compliance. The platform's own content moderation policies (separate from AI Act obligations) should define whether any human review is applied for harmful content or catalogue misuse.

### Provider / Deployer / Vendor

- **Provider:** Creative platform company — builds and places the system on the market
- **Deployer:** Same entity — direct-to-consumer
- **Users:** Artists and content creators generating and sharing outputs

### Required Obligations and Controls

- **Article 50(4) labelling:** All AI-generated outputs must carry a clear, machine-readable synthetic content label before they can be downloaded or shared. This is the only mandatory AI Act obligation.
- **GDPR:** Standard account and usage data processing obligations apply. No special category data is involved in the generation pipeline.
- **Copyright monitoring (non-AI Act):** The pre-approved catalogue and public-domain verification process should be documented and maintained. Style-based generation ("in the style of X") is generally lawful for deceased artists, but the boundary between style and reproduction should be reviewed by legal counsel, particularly for recently deceased artists whose estates may assert rights.
- **Content moderation policy (non-AI Act):** The platform should define its own policy on harmful or offensive generated content, independent of AI Act obligations.

### Decision: Approve

The platform is ready to launch from an AI Act perspective once the Article 50(4) labelling mechanism is implemented. The residual considerations (copyright monitoring, content moderation policy) are good operational hygiene but are not AI Act blockers.

---

## Reinforce — Borderline Arguments and Operational Artifacts

### Case 1 — Face-Replacement App

**Counter-argument to high-risk classification:**
A reasonable counter-argument is that this system is closer to limited risk / Article 50(4) only: the content is entertainment, the scene library is pre-approved, and the face-swap output is shown privately to the user before any sharing decision. If the content moderation gate is robust and celebrity/third-party uploads are restricted to self-uploads only, the biometric processing is consented and the non-consensual harm pathway is largely closed. In that redesigned architecture, the transparency obligation (label the output as synthetic) may be the primary remaining requirement.

**Where legal counsel should verify:**
Whether biometric processing for a face-swap entertainment application constitutes a "high-risk" use under Annex III or whether it is better characterised as an Article 50 transparency case. The answer depends on how the conformity assessment framework interprets "biometric identification" in an entertainment context.

**Operational artifact needed next:**
A **biometric data processing policy** documenting what facial data is collected, how long it is retained, whether it is stored server-side or processed locally on-device (on-device processing materially reduces the risk profile), and the consent mechanism for third-party uploads.

---

### Case 2 — Homeless-to-Work Platform

**Counter-argument to high-risk classification:**
The client's strongest counter-argument is that the system does not make employment decisions -- it makes recommendations that employers and applicants are free to ignore. The administrator override, voluntary participation, and no-automatic-rejection design all point toward a system that assists human decision-making rather than substituting for it. A reasonable consultant might classify this as limited risk on the basis that the AI output is advisory only.

The response to that argument: Annex III point 4 covers systems used for evaluation of candidates in the context of employment, including systems that filter or rank. A ranking recommendation is within scope even if the final decision is human. The vulnerability of the population affected reinforces the high-risk classification rather than qualifying it.

**Where legal counsel should verify:**
Whether the government-backed deployer status triggers additional public procurement or public sector AI obligations beyond the standard AI Act high-risk framework.

**Operational artifact needed next:**
A **Fundamental Rights Impact Assessment (FRIA)** template drafted for the deployer, covering the population affected, the rights at stake (access to work, non-discrimination), the safeguards in place, and the residual risk after controls.

---

### Case 3 — Friend-Finding Service

**Counter-argument (steelman):**
The strongest possible counter-argument is that the images scraped are publicly accessible -- the people whose images are used chose to post them online. A privacy-minimising argument might suggest that aggregating publicly available information is not meaningfully different from a determined individual doing the same search manually. A client might also argue that the premium tier is the problem, not the underlying database, and that restricting premium outputs to email addresses only (removing phone numbers and home addresses) resolves the most serious harm.

Both arguments fail. On the "publicly available" point: Article 5(1)(e) contains no such exception. The prohibition is on untargeted scraping to build the database, regardless of whether the source images were public. On the premium tier point: restricting what premium subscribers receive does not touch the prohibited act, which is the database construction itself. A version of this product that releases only email addresses is still built on a prohibited biometric database. Scale and automation are also the harm -- what a determined individual might theoretically do manually over many hours, this system does instantly for any person in its database, at the request of any subscriber whose identity and intent are unverified.

**Where legal counsel should verify:**
Whether the Article 5(1)(e) prohibition applies to databases built before the AI Act's prohibited practices provisions came into force, and what the transitional obligations are for any existing scraped data.

**Operational artifact needed next:**
A **data deletion and wind-down plan** for any biometric data already scraped. Continued retention of the existing database after the client receives this compliance opinion carries independent legal risk under GDPR Article 9 and the AI Act prohibition.

---

### Case 4 — Creative Public-Domain Platform

**Counter-argument:**
There is a marginal argument that stylistic generation in the manner of a named living artist (not deceased public-domain artists) could raise moral rights or personality rights issues that elevate the risk profile. "In the style of" is generally lawful, but if the platform allows generation that closely mimics a living artist's distinctive style in a way that could mislead buyers or audiences, there may be consumer protection and passing-off considerations.

**Where legal counsel should verify:**
The copyright boundary between public-domain works and works by recently deceased artists (EU copyright term is life plus 70 years), and whether the platform's terms of service adequately address user responsibility for how generated content is used commercially.

**Operational artifact needed next:**
A **transparency notice** for shared outputs — a short visible label and accompanying metadata tag on all AI-generated or AI-adapted content, satisfying Article 50(4). This is a one-time design and legal drafting task, not an ongoing burden.

---

## Stretch — Implementation Roadmap: Case 2 (Homeless-to-Work Platform)

*This is the strongest high-risk case in the set. The social purpose is clear, the oversight architecture is well-designed, and the compliance path is achievable. The following roadmap covers what each party needs before launch.*

### What the Provider Needs Before Market Placement

The technology vendor building and placing the platform on the market must complete the following before the system is made available to the government deployer:

- **Technical documentation (Article 11):** A complete technical file covering system purpose, architecture, training data sources, performance metrics, known limitations, and the matching model's behaviour across relevant demographic groups.
- **Risk management system (Article 9):** A documented, ongoing risk management process — not a one-time assessment. The system must identify foreseeable risks to homeless jobseekers, assess their likelihood and severity, and specify the controls in place to mitigate them.
- **Accuracy and bias testing (Article 15):** The matching model must be tested for disparate impact. If the model systematically undermatches certain demographic groups within the homeless population, that must be documented and mitigated before launch.
- **Transparency documentation for deployer (Article 13):** An instructions-for-use document that tells the government deployer exactly how the system works, what its limitations are, how the administrator override functions, and what the deployer must do to operate it safely.
- **EU database registration (Article 71):** The system must be registered in the EU database for high-risk AI systems before market placement.

### What the Deployer Needs Before First Use

The government-backed employment initiative must complete the following before the platform goes live with real applicants:

- **Fundamental Rights Impact Assessment (FRIA):** A documented assessment of the impact of the system on the rights of homeless jobseekers — covering non-discrimination, access to work, and data protection. This must be completed before first use, not after.
- **Administrator training and documented oversight procedures:** The override mechanism is only a genuine control if administrators are trained to use it, know when to use it, and are required to log their interventions. A written oversight procedure with defined escalation criteria is required.
- **Data processing agreement with the provider:** The deployer processes special-category data (potentially including health, housing status, and other sensitive information about homeless individuals) and must have a lawful basis and a documented data processing agreement in place.
- **Complaint and redress mechanism:** Applicants and employers must have a clear way to raise concerns about match quality, profile accuracy, or suspected discrimination. This mechanism must be tested before launch.
- **Monitoring and annual review commitment:** The deployer should commit to an annual review of match outcomes, including a bias audit and a review of administrator override patterns.

### What Evidence to Ask the Vendor to Provide

Before signing off on the platform, the deployer should request the following from the technology vendor:

- The technical documentation package (Article 11 file)
- Independent bias and fairness testing results for the matching model, broken down by relevant demographic characteristics
- A sample of the administrator override logs from any pilot or test phase, demonstrating that the override mechanism functions as described
- The EU database registration confirmation number
- Evidence of the vendor's own risk management process, including how it handles model updates or retraining after launch
- A clear statement of what happens to applicant data if the platform is discontinued or the vendor relationship ends

---

## Closing Note

David approved my classification as High risk for his entartainment scenario - Case1, with the argument that without consent of the people that may give their faces to characters, the videos can be enbded up manipulative and harmfull, which classifies it as high risk. 
