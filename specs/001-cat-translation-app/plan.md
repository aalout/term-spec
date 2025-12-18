# Implementation Plan: CAT-Based Automatic Translation Application

**Branch**: `001-cat-translation-app` | **Date**: 2025-01-27 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-cat-translation-app/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Build an online CAT-based automatic translation application that supports professional translation workflows with AI-assisted translation, translation memory, terminology management, and quality assurance. The application will be built using Next.js with TypeScript, following FSD (Feature-Sliced Design) architecture, with modular CSS and PostCSS. The system prioritizes translator workflow efficiency, explainability of AI suggestions, and modular component design.

## Technical Context

**Language/Version**: TypeScript 5.x, Node.js 18+  
**Primary Dependencies**: Next.js 14+, React 18+, PostCSS, PostCSS mixins plugin  
**State Management**: Zustand for global state management (lightweight, better TypeScript support, sufficient for workflow state)  
**Storage**: PostgreSQL for production, SQLite for development/testing. Database stores documents, segments, translation memory, terminology, versions, and audit logs.  
**Testing**: Jest, React Testing Library, Playwright for E2E  
**Target Platform**: Web application (modern browsers, responsive design)  
**Project Type**: Web application (Next.js full-stack)  
**Performance Goals**: 
- Page load time < 2 seconds
- Translation suggestion generation < 3 seconds per segment
- Real-time UI updates without blocking
- Support documents up to 50,000 words
**Constraints**: 
- Must be accessible (WCAG 2.1 AA compliance)
- Semantic HTML structure
- Optimized bundle size
- Support for large documents without performance degradation
**Scale/Scope**: 
- Support multiple concurrent translators
- Handle documents with thousands of segments
- Support multiple language pairs
- Scalable architecture for future CAT features

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Translator-First Approach
✅ **PASS**: Next.js and React provide excellent UX capabilities. FSD architecture ensures features are organized around user workflows. UI components will prioritize translator efficiency.

### II. Explainability Over Opacity
✅ **PASS**: All AI suggestions will display confidence scores, source references (TM/AI), and match percentages. UI will clearly indicate suggestion sources and reasoning.

### III. Modular and Extensible Design
✅ **PASS**: FSD architecture naturally supports modular design. CAT components (TM, TB, MT, QA) will be separate features/slices that can be replaced independently. Component boundaries align with constitution requirements.

### IV. Human-in-the-Loop by Default
✅ **PASS**: All translations require explicit approval. UI will provide clear edit, approve, and reject actions. No automatic finalization without human confirmation.

### V. Data Integrity and Linguistic Consistency
✅ **PASS**: Architecture prioritizes TM and terminology consistency. Quality checks run before export. Performance optimizations will not compromise data integrity.

### VI. Language-Agnostic Architecture
✅ **PASS**: Language pairs will be configuration-based, not hardcoded. FSD feature structure supports language-agnostic implementation. No language-specific logic in core components.

### VII. Reproducibility and Auditability
✅ **PASS**: All translation decisions will be logged with timestamps, user actions, and context. Version history will be maintained. Audit trail will be queryable and exportable.

### VIII. Privacy by Design
✅ **PASS**: User data encryption, access controls, and data retention policies will be implemented. No data reuse without explicit consent. Security measures will be built into the architecture from the start.

**Gate Status**: ✅ **ALL GATES PASS** - Proceed to Phase 0 research.

### Post-Design Constitution Check

*Re-evaluated after Phase 1 design completion.*

All constitution principles remain satisfied after detailed design:

- **Modular Design**: FSD architecture with separate entities for TM, Terminology, QA, and Translation components. Each component can be replaced independently.
- **Explainability**: API contracts specify explanation fields for all suggestions. UI will display confidence scores, match percentages, and source references.
- **Language-Agnostic**: Data model uses ISO 639-1 language codes. No hardcoded language logic in core components.
- **Auditability**: Event sourcing pattern for versioning. Complete audit log structure defined in data model.
- **Privacy**: Database encryption, access controls, and audit logging specified in research.md.

**Post-Design Gate Status**: ✅ **ALL GATES PASS** - Ready for task breakdown.

## Project Structure

### Documentation (this feature)

```text
specs/001-cat-translation-app/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
src/
├── app/                    # Next.js App Router
│   ├── (auth)/             # Auth routes
│   ├── (dashboard)/        # Protected routes
│   │   ├── documents/      # Document management
│   │   ├── translate/      # Translation interface
│   │   └── settings/       # User settings
│   └── api/                # API routes
│       ├── documents/      # Document API
│       ├── segments/        # Segment API
│       ├── translation/    # Translation API
│       ├── tm/             # Translation Memory API
│       ├── terminology/    # Terminology API
│       └── qa/             # QA API
├── shared/                 # Shared resources (FSD)
│   ├── ui/                 # UI components
│   │   ├── button/
│   │   ├── input/
│   │   ├── segment-editor/
│   │   └── suggestion-panel/
│   ├── lib/                # Utilities
│   │   ├── document-parser/
│   │   ├── segmenter/
│   │   └── formatters/
│   └── api/                # API client
├── entities/               # Business entities (FSD)
│   ├── document/
│   │   ├── model/
│   │   ├── ui/
│   │   └── api/
│   ├── segment/
│   │   ├── model/
│   │   ├── ui/
│   │   └── api/
│   ├── translation-memory/
│   │   ├── model/
│   │   ├── ui/
│   │   └── api/
│   ├── terminology/
│   │   ├── model/
│   │   ├── ui/
│   │   └── api/
│   └── qa/
│       ├── model/
│       ├── ui/
│       └── api/
├── features/               # Features (FSD)
│   ├── document-upload/
│   ├── translation-editor/
│   ├── tm-matching/
│   ├── terminology-validation/
│   ├── qa-checks/
│   └── export/
├── widgets/                # Complex UI blocks (FSD)
│   ├── translation-workspace/
│   ├── document-list/
│   └── qa-report/
└── pages/                  # Page components (FSD)

public/
├── icons/
└── assets/

styles/
├── globals.css
├── variables.css
└── mixins.css              # PostCSS mixins

tests/
├── unit/                   # Unit tests
├── integration/           # Integration tests
└── e2e/                    # E2E tests (Playwright)
```

**Structure Decision**: Using Next.js App Router with FSD (Feature-Sliced Design) architecture. This structure supports:
- Modular component design (aligns with Constitution Principle III)
- Clear separation of CAT components (TM, TB, MT, QA) as separate entities/features
- Scalability for future features
- Language-agnostic implementation (entities are not language-specific)
- Testability at all levels (unit, integration, E2E)

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

No violations detected. Architecture choices align with constitution principles.
