# EU AI Act Approval Pack

**Consultant:** David Gill  
**Scenario author:** Ioanna Renta  
**Client:** MediFlow GmbH

## Executive Summary

## Executive Summary

MediFlow has submitted four AI implementations for use within medical workflows. Two are classified as high-risk, one carries transparency obligations, and the fourth presents minimal risk. None clearly constitutes a prohibited practice under Article 5 of the EU AI Act. I recommend approving Cases 1 to 3 subject to stronger controls, rigorous testing and effective human oversight, while Case 4 can be approved with its existing clinical review process.

## Case Reviews

### Case 1: ICU Patient Monitoring Module

**Classification:** High-risk

**Rationale:** The AI prioritises patient care by influencing which patients nurses attend to first. An inaccurate score could delay essential treatment and potentially prove fatal.

**Proposed architecture:** The system should provide advisory urgency scores that nurses assess alongside direct clinical observations. Nurses must retain authority to override rankings, while critical or uncertain cases should be escalated to a doctor.

**Roles:** MediFlow GmbH is the provider. The hospital or ICU is the deployer. No separate vendor is specified.

**Required controls:** Clinical validation, accuracy and bias testing, transparency to staff and patients, nurse override authority, audit logs and ongoing performance monitoring.

**Decision:** Approve with controls.### Case 1: ICU Patient Monitoring Module

**Classification:** High-risk

**Rationale:** The AI prioritises patient care by influencing which patients nurses attend to first. An inaccurate score could delay essential treatment and potentially prove fatal.

**Proposed architecture:** The system should provide advisory urgency scores that nurses assess alongside direct clinical observations. Nurses must retain authority to override rankings, while critical or uncertain cases should be escalated to a doctor.

**Roles:** MediFlow GmbH is the provider. The hospital or ICU is the deployer. No separate vendor is specified.

**Required controls:** Clinical validation, accuracy and bias testing, transparency to staff and patients, nurse override authority, audit logs and ongoing performance monitoring.

**Decision:** Approve with controls.

### Case 2: Oncology Decision Support Module

**Classification:** High-risk

**Rationale:** The AI classifies a patient’s cancer stage and ranks potential treatments. An inaccurate output could influence an incorrect diagnosis or unsuitable treatment plan.

**Proposed architecture:** The system should provide classifications, confidence scores and ranked treatment options to an oncologist. The oncologist must review the supporting evidence and retain full authority over diagnosis and treatment.

**Roles:** MediFlow GmbH is the provider. Participating hospitals and oncology departments across the DACH region are the deployers. No separate vendor is specified.

**Required controls:** Independent clinical validation, representative training data, accuracy and bias testing, confidence and limitation warnings, supporting evidence, audit logs, ongoing monitoring and documented oncologist override authority.

**Decision:** Approve with controls.

### Case 3: Mental Health Support Chatbot “Medi”

**Classification:** Limited risk / transparency

**Rationale:** Medi interacts directly with patients but does not clearly identify itself as AI. Users may forget they are speaking to an automated system and form an attachment under a false impression.

**Proposed architecture:** Medi should handle routine supportive conversations while clearly identifying itself as AI. Suspected self-harm or crisis cases must be immediately escalated to a trained human care coordinator or emergency pathway.

**Roles:** MediFlow GmbH is the provider. Participating hospitals, surgeries or clinics are the deployers. No separate vendor is specified.

**Required controls:** Clear AI disclosure at every session, crisis-scenario testing, immediate human escalation, sensitive-data protections, harmful-response monitoring and regular safety audits.

**Decision:** Approve with controls.

### Case 4: Patient Education Content Generator

**Classification:** Minimal risk

**Rationale:** The system only drafts informational patient-education content. A qualified clinical writer reviews and approves every document before it reaches the patient.

**Proposed architecture:** Hospital staff manually enter limited patient information, the AI generates a draft education document, and a qualified clinical writer edits, rejects or approves it before delivery.

**Roles:** MediFlow GmbH is the provider. The hospital’s clinical communications team is the deployer. No separate vendor is specified.

**Required controls:** Mandatory clinical-writer approval, factual accuracy checks, secure handling of patient data, version records, and a clear statement that the document is informational rather than medical advice.

**Decision:** Approve.

## Prohibited-Practice Assessment

None of the four cases clearly matches a prohibited practice under Article 5 of the EU AI Act. Case 1 is invasive and currently lacks transparency and effective oversight, but those deficiencies make it a non-compliant high-risk implementation rather than an automatically prohibited system. Therefore, no prohibited-case redesign is required, although Case 1 must be substantially controlled before deployment.

## What Changed After the Client Discussion

David has approved that the classigication of the first scenario is Prohibited.