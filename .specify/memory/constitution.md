<!--
Sync Impact Report:
Version change: 0.0.0 → 1.0.0 (initial creation)
Modified principles: N/A (initial creation)
Added sections: Core Principles (8 principles), Development Guidelines, Governance
Removed sections: N/A
Templates requiring updates:
  ✅ plan-template.md - Constitution Check section will reference these principles
  ✅ spec-template.md - No changes needed (already generic)
  ✅ tasks-template.md - No changes needed (already generic)
Follow-up TODOs: None
-->

# CAT Translation Application Constitution

## Core Principles

### I. Translator-First Approach
The system MUST prioritize usability, transparency, and control for professional translators rather than fully autonomous black-box translation. All features must be designed with the translator's workflow and needs as the primary consideration. The system should enhance translator productivity without replacing human judgment and expertise.

### II. Explainability Over Opacity
All AI-generated translations, suggestions, and scores MUST be explainable. This includes confidence scores, source references, term matches, and reasoning behind translation suggestions. Users must understand why the system made specific recommendations, enabling informed decision-making and quality control.

### III. Modular and Extensible Design
CAT components (translation memory, terminology database, MT engine, QA checks) MUST be logically separated and replaceable. The architecture must support swapping individual components without requiring system-wide changes. This enables future enhancements, technology upgrades, and customization for different workflows.

### IV. Human-in-the-Loop by Default
The system MUST always allow human review, editing, and override of AI output. No translation should be finalized without explicit human approval. The system must provide clear interfaces for reviewing, editing, and accepting or rejecting AI suggestions. Automation should assist, not replace, human translators.

### V. Data Integrity and Linguistic Consistency
Translation memory and terminology consistency are MORE IMPORTANT than raw translation speed. The system must prioritize maintaining accurate, consistent translations over fast but potentially inconsistent results. Quality metrics must emphasize consistency and accuracy over throughput.

### VI. Language-Agnostic Architecture
The system SHOULD support multiple language pairs without being hardcoded to specific languages. The architecture must not assume specific language characteristics or require code changes to add new language pairs. Language-specific logic should be configurable, not embedded in core system code.

### VII. Reproducibility and Auditability
Translation decisions MUST be traceable for quality review and future improvements. The system must maintain an audit trail of all translation decisions, including which suggestions were used, which were rejected, and why. This enables quality analysis, training improvements, and compliance verification.

### VIII. Privacy by Design
User texts and translations MUST be treated as sensitive data and not reused without explicit consent. The system must implement data protection measures by default, including encryption, access controls, and clear data retention policies. User data must not be used for model training or shared without explicit user permission.

## Development Guidelines

### Code Quality
- Avoid premature optimization. Focus on correctness and clarity first.
- Prefer clarity and correctness over feature quantity.
- All features should map to real CAT-tool workflows.
- User-facing features must be derived from documented user needs and workflows.

### Architecture
- Maintain clear separation between CAT components (TM, TB, MT, QA).
- Design for extensibility and component replacement.
- Ensure language-agnostic implementation patterns.
- Support audit logging for all translation decisions.

### User Experience
- Prioritize translator workflow efficiency.
- Provide clear explanations for all AI suggestions.
- Enable easy review and editing of translations.
- Maintain transparency in system operations.

## Governance

**Constitution Supersedes All Other Practices**: This constitution defines the non-negotiable principles for the CAT Translation Application. All design decisions, implementation plans, and feature specifications must comply with these principles.

**Amendment Procedure**: 
- Amendments require documentation of rationale and impact assessment.
- Version changes follow semantic versioning:
  - MAJOR: Backward incompatible principle removals or redefinitions
  - MINOR: New principle/section added or materially expanded guidance
  - PATCH: Clarifications, wording, typo fixes, non-semantic refinements
- All amendments must be reviewed and approved before implementation.

**Compliance Review**: 
- All PRs and design reviews must verify compliance with constitution principles.
- Constitution violations must be explicitly justified and documented.
- Use this constitution as the primary reference for architectural and design decisions.

**Version**: 1.0.0 | **Ratified**: 2025-01-27 | **Last Amended**: 2025-01-27
