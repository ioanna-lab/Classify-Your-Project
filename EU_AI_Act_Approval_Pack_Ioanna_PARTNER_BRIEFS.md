# EU AI Act Approval Pack — Ioanna Renta
## Partner Briefs — Client Scenarios for Review

> **Instructions for your partner:**
> Below are four client use cases from a single company, MediFlow GmbH. Each describes a module in their AI-powered clinical suite. Your task is to act as a consultant: classify each case under the EU AI Act, propose an AI architecture and operating model, and issue a consulting decision (approve / approve with controls / deny and redesign). Do not ask me for the intended category — infer it from the facts.

---

## About the Client

**Company:** MediFlow GmbH
**Type:** Mid-sized German digital health company
**Context:** MediFlow is building a suite of AI-powered modules for clinical and patient support use. They have approached you for a pre-launch compliance review before any module goes live. They want a consolidated recommendation covering all four products.

---

## Case 1 — ICU Patient Monitoring Module

MediFlow has developed a monitoring module for intensive care units. The system uses ceiling-mounted cameras installed throughout the ICU ward to continuously observe patients. Using computer vision and a proprietary model trained on clinical video data, it analyses facial micro-expressions, body posture, and movement patterns in real time. The model produces a continuous output score for each patient covering estimated emotional distress, inferred pain tolerance level, and a "treatment compliance likelihood" rating.

These scores feed into a nurse prioritisation dashboard. The dashboard ranks patients by urgency and suggests which patients a nurse should attend to next. Nurses can see the ranking but the interface does not highlight that the scores are AI-generated or that cameras are being used for behavioural inference. Patients and families are not informed of the system. The module is intended to reduce response time and help under-resourced nursing teams triage more efficiently.

The system operates continuously, 24 hours a day. Patients in the ICU may be unconscious, sedated, or in acute medical distress during monitoring.

**Data used:** Live camera feeds, historical ICU video labelled by clinical staff
**People affected:** ICU patients (critically ill, potentially unconscious or sedated)
**Human review:** Nurses act on the dashboard ranking but are not told the scores derive from behavioural inference; no formal override or audit process is in place

---

## Case 2 — Oncology Decision Support Module

MediFlow's oncology product is a clinical decision support tool sold as a SaaS platform to hospital networks across the DACH region. Oncologists log in to the platform and submit a patient case: they upload pathology scan images, enter lab results, and provide a structured summary of patient history and current medications.

The system processes these inputs through a multimodal AI model trained on a large proprietary dataset of annotated oncology cases. It returns two outputs: a cancer stage classification (Stage I through IV, with a confidence score) and a ranked list of up to five treatment protocols drawn from current clinical guidelines, ordered by predicted efficacy for the specific patient profile.

The oncologist reviews the outputs on screen, may consult the supporting evidence the model surfaces, and then makes their own clinical decision. They document their decision in the hospital's own patient record system. MediFlow's platform logs the AI outputs but the final treatment plan entered into the hospital record is authored by the oncologist.

**Data used:** Pathology images, lab values, structured patient history, proprietary annotated oncology dataset
**People affected:** Cancer patients across DACH hospital networks
**Human review:** Oncologist reviews all outputs and signs off before any treatment plan is communicated to the patient; MediFlow platform logs AI outputs separately

---

## Case 3 — Mental Health Support Chatbot ("Medi")

Between clinical appointments, MediFlow offers patients access to a conversational AI called "Medi." Medi is presented through the patient-facing mobile app with a profile photo, a first name, and a warm, empathetic conversational style. It checks in with patients daily, asking about mood, sleep, medication adherence, and any side effects they are experiencing.

Medi does not diagnose conditions or recommend changes to prescriptions. It is designed to provide emotional support, reinforce adherence reminders, and help patients feel less alone between appointments. If Medi detects language patterns associated with crisis or self-harm, it automatically escalates to a human care coordinator who contacts the patient within two hours.

The app's onboarding flow includes a terms and conditions screen where the AI nature of Medi is disclosed in paragraph four of a seven-paragraph section. After onboarding, no further disclosure appears during conversations. The interface is designed to feel personal and human — patients have reported in user research that they often forget they are speaking with an automated system.

**Data used:** Patient-reported mood, medication adherence, symptom data entered through conversation; no direct access to clinical records
**People affected:** Patients managing ongoing conditions (oncology, chronic illness) between appointments
**Human review:** Human care coordinator is only engaged on automatic escalation; no human reviews routine daily check-in conversations

---

## Case 4 — Patient Education Content Generator

MediFlow's content module is an internal tool used by the clinical communications team. Staff enter a patient's diagnosis, treatment stage, and relevant lifestyle factors into a form. The system, powered by a fine-tuned LLM, generates a personalised education document: a plain-language summary of the condition, what to expect during the treatment phase, dietary and activity guidance, and a list of symptoms that should prompt the patient to contact their care team.

Every document produced by the system is reviewed and approved by a qualified clinical writer before it is sent to the patient. The clinical writer can edit, reject, or request a new version. Nothing generated by the AI reaches a patient without this sign-off step. The AI has no access to the hospital's patient record system and cannot initiate any clinical action.

The documents are informational only — they explicitly state they are not a substitute for medical advice and direct patients to contact their care team with questions.

**Data used:** Diagnosis label, treatment stage, lifestyle factors (entered manually by staff; not pulled from clinical systems)
**People affected:** Patients receiving post-diagnosis communications
**Human review:** Qualified clinical writer reviews and approves every document before delivery; full editorial override

---

## Your Deliverable

For each case, complete the consulting review table and then write a 3-page max approval pack covering:

1. An executive summary of the overall risk picture across all four cases
2. Your inferred AI Act category for each case, with justification
3. Proposed AI architecture and role map (provider / deployer / vendor, human-in-the-loop placement)
4. Compliance implications and required controls
5. Your decision: **Approve**, **Approve with controls**, or **Deny and redesign**
6. For any prohibited case: a redesign option that moves the client toward a lawful alternative

### Consulting Review Table

| Case | Likely Category | First-Pass Rationale | Proposed AI Architecture | Provider / Deployer / Vendor | Required Obligations or Controls | Decision |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
