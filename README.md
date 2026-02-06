# Lost in Translation – AI for Clear Medical Instructions

## Overview
Lost in Translation is an AI-assisted communication tool designed to help patients in India clearly understand doctor-written medical prescriptions and instructions.

The system focuses strictly on **explaining** existing prescriptions in simple, patient-friendly language without providing medical advice, diagnosis, or treatment recommendations.

This project is built for the **AI for Bharat powered by AWS – Student Track** under the **AI for Communities, Access & Public Impact** theme.

---

## Problem Statement
Patients often leave doctor consultations without fully understanding prescriptions due to:
- Medical abbreviations (bd, pc, sos, hs)
- Mixed language usage
- Time-constrained consultations
- Low health literacy

This communication gap leads to incorrect medication usage, anxiety, and avoidable health risks.

---

## Solution Summary
Lost in Translation:
- Accepts a photo or text of a doctor-written prescription
- Interprets common medical abbreviations
- Converts instructions into clear, step-by-step guidance
- Outputs explanations in English or Hindi
- Explicitly flags ambiguity and advises doctor verification

### Important Boundaries
- ❌ No diagnosis  
- ❌ No treatment recommendations  
- ❌ No dosage modification  
- ❌ No dietary or medical decision-making  

---

## Repository Contents

| File | Description |
|------|------------|
| `requirements.md` | Functional and non-functional requirements, scope, and constraints |
| `design.md` | System architecture, data flow, safety mechanisms, and design rationale |

---

## Technology Overview (High-Level)
- Amazon Bedrock (Foundation Models)
- AWS Translate (English ↔ Hindi)
- AWS Transcribe & Amazon Polly (optional accessibility)
- React Native (mobile-first UI)
- AWS Amplify, API Gateway, AWS Lambda
- Ephemeral processing only (no long-term storage of medical data)

---

## Privacy & Safety
- Stateless, session-based processing
- No permanent storage of prescription images or medical data
- Clear uncertainty handling and mandatory disclaimers
- Explanation-only behavior enforced by design

---

## Disclaimer
This project is a **hackathon prototype** and is **not a medical device**.  
It does not replace professional medical advice. Users should consult healthcare providers for all medical decisions.

---

## Team
**Team Name:** `The Vigilantes`

**Members:**
- `Anand Kashyap`
- `Madhukar Kumar`
- `Ritesh Yadav` 
- `Zaid Ali` 

---

## Hackathon
**AI for Bharat powered by AWS**  
Student Track – AI for Communities, Access & Public Impact
