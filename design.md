# Design Document: Lost in Translation - AI for Clear Medical Instructions

## Overview

Lost in Translation is a stateless, linear processing system that transforms doctor-written medical prescriptions into clear, culturally-appropriate explanations for patients in India. The system operates as a structured interpretation pipeline with mandatory safety gates, designed specifically for hackathon demonstration under the "AI for Communities, Access & Public Impact" track.

The system addresses communication failures between doctors and patients by providing structured explanation of existing medical instructions without adding, modifying, or recommending any medical content. All AI components operate within strict safety boundaries using predefined schemas and validation templates.

## Architecture

The system follows a linear, stateless pipeline architecture with four mandatory processing stages and integrated safety monitoring:

```mermaid
graph TD
    A[User Input] --> B[Input Processing Stage]
    B --> C[Interpretation Stage]
    C --> D[Safety Gate - Mandatory]
    D --> E[Explanation Generation Stage]
    E --> F[Output Formatting Stage]
    F --> G[User Output]
    
    H[Safety Monitor] --> D
    H --> C
    H --> E
    
    I[Language Processor] --> E
    I --> F
```

**Text-based Architecture Flow:**
1. User Input (image/text) → Input Processing Stage (OCR/normalization)
2. Input Processing Stage → Interpretation Stage (abbreviation expansion)
3. Interpretation Stage → Safety Gate (validation checkpoint)
4. Safety Gate → Explanation Generation Stage (simple language conversion)
5. Explanation Generation Stage → Output Formatting Stage (language localization)
6. Output Formatting Stage → User Output (final explanations)

### Core Components

1. **Input Processing Stage**: OCR extraction and text normalization with manual fallback
2. **Interpretation Stage**: Structured parsing of medical abbreviations using predefined mappings
3. **Safety Gate**: Mandatory validation checkpoint that flags uncertainty and enforces scope boundaries
4. **Explanation Generation Stage**: Template-based conversion to simple language with cultural context
5. **Output Formatting Stage**: Language-specific formatting with preserved critical medical terms

### Safety Monitor Integration

The Safety Monitor operates as a cross-cutting component that validates every processing stage against predefined safety rules. It uses structural validation rather than medical reasoning to identify:
- Missing or ambiguous information requiring doctor verification
- Scope violations that exceed explanation-only boundaries
- Translation risks that could compromise medical accuracy

## Components and Interfaces

### Input Processing Component

**Purpose**: Extract and normalize prescription text from images or manual input

**AI Justification**: OCR requires machine learning models for text recognition in varied handwriting styles, image qualities, and mixed language contexts. Rule-based systems cannot handle the variability in prescription formats, lighting conditions, and handwriting patterns.

**Interfaces**:
- Input: Image files (JPEG, PNG) or text strings
- Output: Structured text with confidence scores
- Fallback: Manual text entry interface

**Safety Constraints**: 
- No interpretation of extracted text
- Confidence scoring for uncertainty flagging
- Graceful degradation to manual input

### Medical Abbreviation Interpreter

**Purpose**: Convert standard medical abbreviations to full terms using structured mappings

**AI Justification**: While basic abbreviations could use rule-based lookup, contextual disambiguation requires natural language understanding. Abbreviations like "pc" (post cibum) vs "pc" (after meals) in different contexts, or handling variations in spacing, punctuation, and case require semantic understanding beyond simple string matching.

**Interfaces**:
- Input: Normalized prescription text
- Output: Expanded abbreviations with confidence flags
- Validation: Predefined abbreviation schema

**Safety Constraints**:
- Limited to predefined abbreviation dictionary
- Flags ambiguous or unknown abbreviations
- Never infers meaning beyond established medical standards

### Explanation Generator

**Purpose**: Convert medical instructions into culturally-appropriate, simple language explanations

**AI Justification**: This component requires sophisticated natural language processing. Converting "Take 1 tablet bd pc" to "Take 1 tablet twice daily after breakfast and dinner, because food helps your stomach process this medicine better" requires:
- Semantic understanding of medical intent
- Cultural knowledge of Indian meal patterns
- Language simplification while preserving accuracy
- Contextual reasoning about why instructions matter

Rule-based systems cannot handle the combinatorial complexity of medical instructions, cultural contexts, and language simplification requirements.

**Interfaces**:
- Input: Structured medical instructions with abbreviations expanded
- Output: Simple language explanations with cultural context
- Templates: Predefined explanation patterns for safety

**Safety Constraints**:
- Uses validated explanation templates
- Never adds medical advice beyond doctor's instructions
- Preserves all critical medical information exactly as prescribed
- All "why" explanations derive from standard, non-patient-specific medical references

### Language Localization Layer

**Purpose**: Provide Hindi translations while preserving medical accuracy

**AI Justification**: Medical translation requires understanding of:
- Which terms are safe to translate vs preserve in original form
- Cultural adaptation of timing and meal references
- Maintaining medical precision while improving comprehension

Simple word-for-word translation would be dangerous for medical content. The system needs semantic understanding to identify critical terms that must be preserved and concepts that can be safely adapted.

**Interfaces**:
- Input: English explanations with marked critical terms
- Output: Hindi explanations with preserved medical terms
- Validation: Whitelist of safe translation mappings

**Safety Constraints**:
- Never translates medication names or dosages
- Uses controlled vocabulary for verified translations
- Defaults to original language when translation introduces ambiguity
- Flags potential cultural conflicts with medical requirements

### Safety Gate Component

**Purpose**: Mandatory validation checkpoint that enforces scope boundaries and flags uncertainty

**Interfaces**:
- Input: All processing stage outputs
- Output: Safety validation results with uncertainty flags
- Escalation: Doctor verification recommendations

**Validation Rules**:
- Scope boundary enforcement (explanation-only)
- Completeness checking (missing dosage, unclear instructions)
- Translation safety validation
- Medical advice detection and blocking

## Data Models

### Prescription Input Model
```
PrescriptionInput {
  imageData?: ImageFile
  manualText?: string
  additionalContext?: string
  preferredLanguage: "english" | "hindi"
  timestamp: DateTime
}
```

### Parsed Prescription Model
```
ParsedPrescription {
  medications: Medication[]
  instructions: Instruction[]
  uncertainties: UncertaintyFlag[]
  ocrConfidence?: number
}

Medication {
  name: string (preserved exactly as written)
  dosage: string (preserved exactly as written)
  frequency: string
  timing: string
  duration?: string
}

Instruction {
  originalText: string
  expandedAbbreviations: AbbreviationMapping[]
  medicalIntent: string
  culturalContext?: string
}
```

### Safety Validation Model
```
SafetyValidation {
  scopeCompliance: boolean
  uncertaintyFlags: UncertaintyFlag[]
  translationRisks: TranslationRisk[]
  doctorVerificationRequired: boolean
  processingAllowed: boolean
}

UncertaintyFlag {
  type: "illegible" | "ambiguous" | "incomplete" | "unknown_abbreviation"
  location: string
  severity: "warning" | "blocking"
  recommendation: string
}
```

### Output Explanation Model
```
PatientExplanation {
  medications: SimplifiedMedication[]
  generalGuidance: string[]
  uncertaintyWarnings: string[]
  doctorVerificationItems: string[]
  language: "english" | "hindi"
  disclaimers: string[]
}

SimplifiedMedication {
  name: string (original)
  purpose: string (simple explanation)
  instructions: SimpleInstruction[]
  sideEffectGuidance?: string
  warnings?: string[]
}

SimpleInstruction {
  when: string (culturally adapted timing)
  how: string (simple method)
  why?: string (brief rationale)
  originalMedicalText: string (preserved)
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Medical Information Preservation
*For any* prescription input with medication names and dosages, the system output should contain those exact names and dosages without modification
**Validates: Requirements 5.3, 11.1, 11.2**

### Property 2: Abbreviation Expansion Consistency
*For any* standard medical abbreviation in the predefined dictionary, the system should consistently expand it to the same full form across all processing instances
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5, 2.6**

### Property 3: Safety Gate Enforcement
*For any* processing pipeline execution, if the Safety Gate identifies uncertainty or scope violations, the system should flag these issues and recommend doctor verification
**Validates: Requirements 4.1, 4.2, 4.5**

### Property 4: Language Safety Preservation
*For any* Hindi translation output, all medication names and numerical dosages should remain in their original English form exactly as prescribed
**Validates: Requirements 11.1, 11.2, 11.5**

### Property 5: Scope Boundary Compliance
*For any* system output, the explanations should only interpret existing doctor instructions without adding medical advice, treatment recommendations, or diagnostic information
**Validates: Requirements 9.1, 9.2, 9.3, 9.4**

### Property 6: Uncertainty Flagging Completeness
*For any* prescription input with illegible text, missing dosages, or ambiguous abbreviations, the system should explicitly flag these uncertainties and recommend doctor verification
**Validates: Requirements 4.1, 4.2, 2.7**

### Property 7: Cultural Adaptation Safety
*For any* meal timing or daily routine adaptation, the underlying medical intent and timing requirements should be preserved while making explanations culturally relevant
**Validates: Requirements 3.2, 3.3, 11.3, 11.6**

## Error Handling

### Input Processing Errors
- OCR failure: Automatic fallback to manual text input
- Poor image quality: Request for clearer image with manual input option
- Network connectivity issues: Clear indication of offline vs online features

### Interpretation Errors
- Unknown abbreviations: Flag as uncertain, recommend doctor verification
- Ambiguous instructions: Present best interpretation with uncertainty warning
- Missing critical information: Explicit gaps identification with doctor consultation recommendation

### Safety Gate Violations
- Scope boundary violations: Block processing, display appropriate disclaimers
- High uncertainty levels: Require explicit user acknowledgment of limitations
- Translation safety risks: Default to original language with explanations

### System Errors
- Processing failures: Graceful degradation with clear error messages
- Timeout issues: Partial results with completion status
- Data validation errors: Specific guidance on input requirements

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive validation:

**Unit Testing Focus**:
- Specific abbreviation expansions with known inputs and outputs
- Error handling scenarios with malformed inputs
- Safety gate validation with boundary condition examples
- Language preservation with specific medical terms
- Cultural adaptation examples with known meal timing scenarios

**Property-Based Testing Focus**:
- Universal properties across all valid prescription inputs
- Comprehensive input coverage through randomized test generation
- Safety boundary enforcement across all possible processing paths
- Language safety validation across all translation scenarios

### Property-Based Testing Configuration

- **Testing Library**: Hypothesis (Python) or fast-check (JavaScript) for randomized input generation
- **Minimum Iterations**: 100 test cases per property to ensure statistical coverage
- **Test Tagging**: Each property test tagged with format: **Feature: lost-in-translation, Property {number}: {property_text}**
- **Hackathon Note**: This comprehensive testing strategy represents the full validation approach; the hackathon prototype will implement a representative subset of these tests.

### Test Categories

1. **Input Validation Tests**: Verify OCR processing and manual input handling
2. **Abbreviation Interpretation Tests**: Validate consistent expansion of medical abbreviations
3. **Safety Gate Tests**: Ensure uncertainty flagging and scope boundary enforcement
4. **Language Safety Tests**: Verify preservation of critical medical information during translation
5. **Cultural Adaptation Tests**: Validate medical intent preservation during cultural contextualization
6. **Error Handling Tests**: Verify graceful degradation and appropriate error messaging

## Requirements Traceability Summary

### Core Processing Components
- **Input Processing Stage** → Requirements 1.1, 1.2, 1.5, 10.1
- **Medical Abbreviation Interpreter** → Requirements 2.1-2.7
- **Explanation Generator** → Requirements 3.1-3.5
- **Language Localization Layer** → Requirements 5.1-5.7, 11.1-11.7

### Safety and Validation Components
- **Safety Monitor** → Requirements 4.1-4.5, 9.1-9.5
- **Safety Gate** → Requirements 4.1, 4.2, 4.5, 11.6, 11.7

### User Interface Components
- **User Interface** → Requirements 7.1-7.5, 8.4
- **Error Handling System** → Requirements 10.1-10.5

### Data and Privacy Components
- **Data Processing Pipeline** → Requirements 8.1-8.5
- **Output Formatting** → Requirements 6.1-6.5