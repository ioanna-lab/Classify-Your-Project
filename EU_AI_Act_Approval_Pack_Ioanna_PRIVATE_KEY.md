# EU AI Act Approval Pack — Ioanna Renta
## PRIVATE ANSWER KEY
> **Do not share this file with your partner.**
> This document contains the intended category labels and rationale for all four MediFlow GmbH client scenarios.

---

## Private Answer Key Table

| Case | Intended Category | Why You Chose It |
|---|---|---|
| 1 | **Prohibited** | Real-time biometric inference (emotional state, pain tolerance) from cameras on ICU patients without disclosure. Likely falls under Article 5(1)(f) — exploitation of vulnerabilities — and Article 5 biometric categorisation prohibitions. The covert nature and vulnerable population (unconscious or critically ill) make any redesign short of full removal of the covert inference layer legally necessary. |
| 2 | **High-risk** | AI-assisted cancer staging and treatment protocol ranking sits squarely in Annex III, point 5(a): AI systems intended to be used for making decisions or assisting in making decisions in the area of healthcare. The human-in-the-loop (oncologist sign-off) is present but does not remove the high-risk classification — it is a required control, not an exemption. |
| 3 | **Limited risk / transparency** | A conversational AI persona used in a patient-facing mental health support context. The system does not make clinical decisions, so it avoids Annex III. The primary obligation is Article 50(1): users must be informed they are interacting with an AI system. The humanised interface (name, photo, warm tone) creates a real transparency risk if disclosure is buried or ambiguous. |
| 4 | **Minimal risk** | AI-generated patient education content with a human clinical writer reviewing every output before patient delivery. No autonomous decision, no Annex III exposure, no real-time biometric inference. The main compliance flags are GDPR (processing health data for personalisation) and general accuracy/misleading claims risk — not AI Act obligations. |

---

## Case 1 — Prohibited: Silent ICU Monitoring Module

**Intended category:** Prohibited (Article 5)

**Why:**
The system performs real-time biometric categorisation of patients in a state of extreme vulnerability — unconscious, sedated, or in acute distress — without any form of disclosure or consent. Article 5(1) prohibits AI systems that exploit the vulnerabilities of specific groups and certain forms of real-time remote biometric inference. The covert triage consequence (nurse prioritisation queue shaped by the AI output) means the system also affects care allocation without the patient's knowledge. No redesign of this exact architecture is lawful; the covert biometric inference layer must be removed entirely. A lawful alternative would replace camera-based emotion inference with a clinician-administered pain assessment tool with documented escalation criteria.

**Key articles triggered:**
- Article 5(1)(b) — subliminal techniques or exploitation of vulnerabilities
- Article 5(1)(f) — real-time remote biometric categorisation (context-dependent; to be verified with legal counsel)
- GDPR Article 9 — processing of special category biometric data

**Redesign path:** Replace covert camera inference with a structured nurse observation protocol. AI may be used to *schedule* assessments or *flag* nurse alerts based on physiological monitoring data (heart rate, blood pressure) — not to infer emotional or psychological state covertly.

---

## Case 2 — High-Risk: Oncology Decision Support Module

**Intended category:** High-risk (Annex III, point 5(a))

**Why:**
The system ingests pathology scans, lab results, and patient history to classify cancer stage and rank treatment protocols. This directly assists a consequential medical decision that affects a patient's life. Annex III explicitly lists AI systems intended for clinical decision support in healthcare as high-risk. High-risk status is not removed by the presence of a human reviewer — the oncologist sign-off is a *required control*, not a reclassification trigger.

**Key obligations triggered:**
- Article 9 — risk management system (documented, ongoing)
- Article 10 — data governance and training data quality
- Article 13 — transparency and provision of information to deployers
- Article 14 — human oversight (the oncologist review mechanism must be genuine and documented)
- Article 15 — accuracy, robustness, and cybersecurity standards
- Conformity assessment before market placement (Article 43)
- EU database registration (Article 71)

**Provider / deployer split:**
- **Provider:** MediFlow GmbH (builds and places the system on the market as a SaaS product)
- **Deployer:** Hospital network (uses the system in a specific clinical context)
- Both carry distinct obligations; the deployer must conduct a Fundamental Rights Impact Assessment (FRIA) before first use.

---

## Case 3 — Limited Risk / Transparency: Medi Mental Health Chatbot

**Intended category:** Limited risk — transparency obligations (Article 50)

**Why:**
"Medi" is a conversational AI that checks in on mood, medication adherence, and side effect symptoms between appointments. It does not diagnose, prescribe, or make autonomous decisions. It escalates to a human coordinator when crisis language is detected. This means it avoids Annex III high-risk classification. However, the humanised persona — a name, a profile photo, a warm conversational tone — triggers Article 50(1): the system must clearly disclose that the user is interacting with an AI, in a way that is timely, visible, and unambiguous. If the disclosure is buried in terms and conditions or presented after the user has already engaged emotionally, it is non-compliant.

**Key obligations triggered:**
- Article 50(1) — disclosure obligation: users must be informed they are interacting with an AI system before or at first interaction
- GDPR Article 9 — health-related data processed during conversations (mood, medication, symptoms) is special category data
- General accuracy and safety considerations: crisis escalation logic must be tested and documented

**Design note:** The chatbot's escalation pathway (to a human coordinator when crisis language is detected) is a positive design feature. However, it must be reliable — an underfired escalation in a mental health context could constitute a safety failure even without AI Act high-risk classification.

---

## Case 4 — Minimal Risk: Patient Education Content Generator

**Intended category:** Minimal risk

**Why:**
The system uses an LLM to generate personalised post-diagnosis education materials. A clinical writer reviews and approves every output before it reaches the patient. The AI has no access to the clinical record in any decision-making capacity, and plays no role in diagnosis, treatment, or triage. This architecture — AI draft, human approval gate, patient-facing output — sits outside Annex III and outside Article 5. It does not trigger Article 50 transparency obligations because it is not an interactive AI persona.

**Residual flags (not AI Act, but worth noting):**
- GDPR Article 9 — if personalisation is driven by diagnosis data, that is special category data processing requiring explicit consent and a lawful basis
- Accuracy and misleading claims risk — incorrect or outdated clinical information in patient materials, even approved by a human writer, could constitute a patient safety issue
- Potential Medical Device Regulation (MDR) consideration if the content is ever positioned as clinical guidance rather than general education

**Design note:** The human approval gate is the key compliance feature here. If that gate were removed — e.g., content sent directly to patients without review — the risk profile would need reassessment, particularly under MDR and GDPR.
