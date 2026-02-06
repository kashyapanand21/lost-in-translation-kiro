# Requirements Document

## Introduction

Lost in Translation is an AI-assisted communication tool designed to bridge the communication gap between doctors and patients in India. The system interprets medical prescriptions and doctor instructions, converting them into clear, culturally-appropriate explanations in the patient's preferred language. This hackathon prototype addresses the critical problem of medication non-compliance and misunderstanding that occurs when patients leave consultations without fully comprehending their treatment instructions.

The system is designed for the "AI for Bharat powered by AWS" hackathon (Student Track) under the "AI for Communities, Access & Public Impact" category, focusing on improving healthcare accessibility through better communication.

## Glossary

- **Medical_Interpreter**: The AI system that processes and explains medical instructions
- **Prescription_Parser**: Component that extracts information from prescription images or text
- **Language_Processor**: Component that converts medical terminology into simple explanations
- **User_Interface**: The mobile-friendly interface for patient interaction
- **Safety_Monitor**: Component that identifies uncertain or potentially dangerous situations
- **Explanation_Generator**: Component that creates personalized, culturally-appropriate instructions

## Requirements

### Requirement 1: Prescription Input Processing

**User Story:** As a patient, I want to input my prescription information easily, so that I can get clear explanations of my medication instructions.

#### Acceptance Criteria

1. WHEN a user uploads a prescription image, THE Prescription_Parser SHALL extract text using OCR technology
2. WHEN OCR fails or produces unclear results, THE User_Interface SHALL provide a manual text input fallback option
3. WHEN a user provides additional verbal context about doctor instructions, THE Medical_Interpreter SHALL incorporate this information into the analysis
4. WHEN prescription text contains common medical abbreviations (bd, od, pc, ac, hs, sos), THE Prescription_Parser SHALL recognize and flag them for interpretation
5. WHERE image quality is poor, THE System SHALL request a clearer image or suggest manual input

### Requirement 2: Medical Abbreviation Interpretation

**User Story:** As a patient, I want medical abbreviations and terminology explained in simple terms, so that I understand exactly when and how to take my medications.

#### Acceptance Criteria

1. WHEN the system encounters "bd" or "BID", THE Medical_Interpreter SHALL interpret it as "twice daily"
2. WHEN the system encounters "od" or "OD", THE Medical_Interpreter SHALL interpret it as "once daily"
3. WHEN the system encounters "pc", THE Medical_Interpreter SHALL interpret it as "after meals"
4. WHEN the system encounters "ac", THE Medical_Interpreter SHALL interpret it as "before meals"
5. WHEN the system encounters "hs", THE Medical_Interpreter SHALL interpret it as "at bedtime"
6. WHEN the system encounters "sos" or "SOS", THE Medical_Interpreter SHALL interpret it as "only when needed" and provide specific guidance
7. WHEN abbreviations are ambiguous or context-dependent, THE Safety_Monitor SHALL flag them for user verification

### Requirement 3: Clear Instruction Generation

**User Story:** As a patient with limited medical knowledge, I want medication instructions explained in simple language with cultural context, so that I can follow them correctly in my daily routine.

#### Acceptance Criteria

1. THE Explanation_Generator SHALL convert all medical instructions into simple, non-technical language
2. WHEN explaining meal-related instructions, THE System SHALL provide context relevant to Indian meal patterns (breakfast, lunch, dinner)
3. WHEN describing medication timing, THE System SHALL use familiar time references (morning, afternoon, evening, bedtime)
4. THE System SHALL explain the basic purpose of each medication in simple terms without providing medical diagnosis
5. WHEN multiple medications are prescribed, THE System SHALL organize instructions clearly to prevent confusion

### Requirement 4: Safety and Uncertainty Management

**User Story:** As a patient, I want to know when medication instructions are unclear or potentially serious, so that I can seek clarification from my doctor when necessary.

#### Acceptance Criteria

1. WHEN prescription text is illegible or ambiguous, THE Safety_Monitor SHALL explicitly state uncertainty and recommend doctor verification
2. WHEN dosage information is missing or unclear, THE System SHALL flag this as requiring doctor confirmation
3. WHEN potentially serious side effects are mentioned, THE System SHALL distinguish them from common minor side effects
4. THE System SHALL never provide medical advice beyond explaining existing doctor instructions
5. WHEN medication information is incomplete or unclear, THE System SHALL recommend consulting the prescribing doctor

### Requirement 5: Multi-language Support with Safety Constraints

**User Story:** As a patient who is more comfortable with Hindi than English, I want explanations in my preferred language, so that I can understand instructions without language barriers while maintaining medical accuracy.

#### Acceptance Criteria

1. THE User_Interface SHALL allow users to select their preferred output language (English or Hindi)
2. WHEN Hindi is selected, THE Language_Processor SHALL provide explanations in clear, simple Hindi while preserving critical medical terms in their original form
3. WHEN translating medical instructions, THE System SHALL never alter dosage numbers, medication names, or timing specifications
4. THE System SHALL maintain a controlled vocabulary of verified medical translations to prevent mistranslation of critical terms
5. WHERE medical terms have no safe Hindi equivalent, THE System SHALL keep the English term and provide a simple explanation in Hindi
6. THE System SHALL flag any translation uncertainty and recommend verification with the prescribing doctor
7. THE Language_Processor SHALL prioritize safety over linguistic comfort, keeping critical information in its original medical form when translation risks exist

### Requirement 6: Side Effect and Warning Information

**User Story:** As a patient, I want to understand which side effects are normal and which require immediate medical attention, so that I can respond appropriately without panic or negligence.

#### Acceptance Criteria

1. WHEN common minor side effects are explained, THE System SHALL clearly label them as "usually mild and temporary"
2. WHEN serious warning signs are mentioned, THE System SHALL clearly label them as "contact doctor immediately"
3. THE System SHALL provide general guidance on what to do if side effects occur
4. THE System SHALL never diagnose whether a patient is experiencing side effects
5. WHEN side effect information is incomplete or unclear, THE System SHALL recommend discussing with the doctor

### Requirement 7: User Interface and Accessibility

**User Story:** As a patient who may not be tech-savvy, I want a simple and intuitive interface, so that I can easily get the information I need without confusion.

#### Acceptance Criteria

1. THE User_Interface SHALL be optimized for mobile devices with large, clear text
2. WHEN displaying instructions, THE System SHALL use bullet points and numbered lists for clarity
3. THE User_Interface SHALL include prominent disclaimers that this is not medical advice
4. THE System SHALL provide step-by-step guidance rather than overwhelming users with all information at once
5. WHEN users need help, THE User_Interface SHALL provide clear instructions on how to use each feature

### Requirement 8: Data Privacy and Security

**User Story:** As a patient, I want my medical information to remain private and secure, so that I can use the system without privacy concerns.

#### Acceptance Criteria

1. THE System SHALL not store prescription images or medical data by default
2. WHEN processing is complete, THE System SHALL offer users the option to delete their input data
3. THE System SHALL process data locally where possible to minimize data transmission
4. THE System SHALL include clear privacy notices about data handling
5. WHERE data must be transmitted for processing, THE System SHALL use secure, encrypted connections

### Requirement 9: Scope Limitations and Medical Disclaimers

**User Story:** As a patient, I want to clearly understand what the system can and cannot do, so that I use it appropriately and maintain proper medical care.

#### Acceptance Criteria

1. THE System SHALL prominently display that it does not provide medical diagnosis or treatment advice
2. THE System SHALL clearly state that it only interprets existing doctor instructions
3. THE System SHALL never recommend changing medication dosages or stopping treatments
4. THE System SHALL never suggest alternative medications or treatments
5. THE System SHALL always recommend consulting healthcare providers for medical decisions

### Requirement 10: Error Handling and Fallback Options

**User Story:** As a patient, I want the system to work reliably and provide alternatives when technology fails, so that I can still get help understanding my medications.

#### Acceptance Criteria

1. WHEN OCR fails completely, THE System SHALL gracefully switch to manual input mode
2. WHEN AI interpretation is uncertain, THE System SHALL provide the best available explanation with clear uncertainty warnings
3. WHEN technical errors occur, THE User_Interface SHALL display helpful error messages in simple language
4. THE System SHALL provide contact information for technical support during the hackathon demonstration
5. WHEN internet connectivity is poor, THE System SHALL indicate which features require online access

### Requirement 11: Language Safety and Medical Accuracy

**User Story:** As a patient receiving translated medical instructions, I want to be confident that critical medical information is preserved accurately, so that I don't receive incorrect guidance due to translation errors.

#### Acceptance Criteria

1. THE System SHALL never translate medication names, maintaining them in their original prescribed form
2. THE System SHALL never translate numerical dosages, keeping all numbers exactly as prescribed
3. WHEN cultural adaptation is applied to meal timing or daily routines, THE System SHALL preserve the medical intent of the original instruction
4. THE Language_Processor SHALL maintain a whitelist of safe-to-translate medical concepts and avoid translating anything not on this list
5. WHEN translation introduces any ambiguity, THE System SHALL default to the original language with simple explanations
6. THE System SHALL include explicit warnings when cultural adaptations might conflict with medical requirements
7. THE Safety_Monitor SHALL flag any instruction where language or cultural adaptation could compromise medical safety