# Tasks: CAT-Based Automatic Translation Application

**Input**: Design documents from `/specs/001-cat-translation-app/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Tests are OPTIONAL - not explicitly requested in specification, so test tasks are not included. Focus on implementation tasks.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: Following FSD architecture with Next.js App Router
- Paths: `src/app/`, `src/shared/`, `src/entities/`, `src/features/`, `src/widgets/`

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create Next.js project with TypeScript configuration in project root
- [ ] T002 [P] Install and configure dependencies: Next.js 14+, React 18+, TypeScript 5.x, Zustand, PostCSS, PostCSS mixins plugin
- [ ] T003 [P] Setup FSD directory structure: src/shared/, src/entities/, src/features/, src/widgets/, src/app/
- [ ] T004 [P] Configure PostCSS with mixins plugin in postcss.config.js
- [ ] T005 [P] Setup CSS structure: styles/globals.css, styles/variables.css, styles/mixins.css
- [ ] T006 [P] Configure ESLint and Prettier for TypeScript/React
- [ ] T007 [P] Setup Jest and React Testing Library in tests/unit/
- [ ] T008 [P] Setup Playwright for E2E tests in tests/e2e/
- [ ] T009 Initialize Git repository and create .gitignore

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T010 Setup PostgreSQL database schema and migrations framework in database/migrations/
- [ ] T011 [P] Create database connection utilities in src/shared/lib/database/
- [ ] T012 [P] Implement authentication/authorization framework (NextAuth.js) in src/app/api/auth/
- [ ] T013 [P] Create base API route structure and middleware in src/app/api/
- [ ] T014 [P] Setup error handling infrastructure in src/shared/lib/errors/
- [ ] T015 [P] Setup logging infrastructure in src/shared/lib/logger/
- [ ] T016 [P] Create environment configuration management in src/shared/lib/config/
- [ ] T017 [P] Create base UI components: Button in src/shared/ui/button/, Input in src/shared/ui/input/
- [ ] T018 [P] Setup Zustand store structure in src/shared/lib/store/
- [ ] T019 [P] Create API client utilities in src/shared/api/
- [ ] T020 Create User entity model in src/entities/user/model/
- [ ] T021 [P] Setup database indexes for performance optimization

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Basic Translation Workflow (Priority: P1) 🎯 MVP

**Goal**: Enable professional translators to upload source text, receive AI-generated translation suggestions, edit them, and export the final translation. This is the core workflow that delivers immediate value.

**Independent Test**: Upload a document, receive AI translation suggestions, edit segments manually, and export the translated document. This delivers a complete translation workflow without requiring TM, terminology, or QA features.

### Implementation for User Story 1

- [ ] T022 [US1] Create Document entity model in src/entities/document/model/document.ts
- [ ] T023 [US1] Create Segment entity model in src/entities/segment/model/segment.ts
- [ ] T024 [US1] Create database tables for Document and Segment in database/migrations/001_create_documents_segments.sql
- [ ] T025 [US1] Implement document parser service in src/shared/lib/document-parser/ (supports DOCX, XLSX, TXT, HTML)
- [ ] T026 [US1] Implement text segmenter service in src/shared/lib/segmenter/ (sentence/paragraph segmentation)
- [ ] T027 [US1] Create document upload API endpoint POST /api/documents in src/app/api/documents/route.ts
- [ ] T028 [US1] Create document list API endpoint GET /api/documents in src/app/api/documents/route.ts
- [ ] T029 [US1] Create document detail API endpoint GET /api/documents/[id] in src/app/api/documents/[id]/route.ts
- [ ] T030 [US1] Create segments list API endpoint GET /api/documents/[id]/segments in src/app/api/documents/[id]/segments/route.ts
- [ ] T031 [US1] Create segment detail API endpoint GET /api/segments/[id] in src/app/api/segments/[id]/route.ts
- [ ] T032 [US1] Create segment update API endpoint PATCH /api/segments/[id] in src/app/api/segments/[id]/route.ts
- [ ] T033 [US1] Implement AI translation service interface in src/shared/lib/translation/translation-service.ts
- [ ] T034 [US1] Implement AI translation adapter (OpenAI or similar) in src/shared/lib/translation/adapters/
- [ ] T035 [US1] Create translation suggestion API endpoint POST /api/segments/[id]/suggestions in src/app/api/segments/[id]/suggestions/route.ts
- [ ] T036 [US1] Create get suggestions API endpoint GET /api/segments/[id]/suggestions in src/app/api/segments/[id]/suggestions/route.ts
- [ ] T037 [US1] Create accept suggestion API endpoint POST /api/segments/[id]/suggestions/[suggestionId]/accept in src/app/api/segments/[id]/suggestions/[suggestionId]/accept/route.ts
- [ ] T038 [US1] Create reject suggestion API endpoint POST /api/segments/[id]/suggestions/[suggestionId]/reject in src/app/api/segments/[id]/suggestions/[suggestionId]/reject/route.ts
- [ ] T039 [US1] Implement document export service in src/shared/lib/formatters/ (supports DOCX, XLSX, TXT, HTML)
- [ ] T040 [US1] Create document export API endpoint POST /api/documents/[id]/export in src/app/api/documents/[id]/export/route.ts
- [ ] T041 [US1] Create Document entity UI components in src/entities/document/ui/
- [ ] T042 [US1] Create Segment entity UI components in src/entities/segment/ui/
- [ ] T043 [US1] Create document upload feature in src/features/document-upload/
- [ ] T044 [US1] Create translation editor feature in src/features/translation-editor/
- [ ] T045 [US1] Create export feature in src/features/export/
- [ ] T046 [US1] Create translation workspace widget in src/widgets/translation-workspace/
- [ ] T047 [US1] Create document list widget in src/widgets/document-list/
- [ ] T048 [US1] Create documents page in src/app/(dashboard)/documents/page.tsx
- [ ] T049 [US1] Create translation page in src/app/(dashboard)/translate/[documentId]/page.tsx
- [ ] T050 [US1] Implement auto-save functionality for segments in src/features/translation-editor/
- [ ] T051 [US1] Add loading states and error handling to all UI components
- [ ] T052 [US1] Implement accessibility features (ARIA labels, keyboard navigation) in all UI components

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently. Users can upload documents, translate segments, and export results.

---

## Phase 4: User Story 2 - Translation Memory Integration (Priority: P2)

**Goal**: Enable the system to match source segments against existing translation memory and automatically suggest exact or fuzzy matches, reducing repetitive translation work.

**Independent Test**: Have a TM database with existing translations, upload a document with matching segments, verify that matches are highlighted and suggested, and confirm that approved translations are stored back to TM.

### Implementation for User Story 2

- [ ] T053 [US2] Create TranslationMemoryEntry entity model in src/entities/translation-memory/model/translation-memory-entry.ts
- [ ] T054 [US2] Create database table for TranslationMemoryEntry in database/migrations/002_create_translation_memory.sql
- [ ] T055 [US2] Setup PostgreSQL pg_trgm extension for fuzzy matching in database/migrations/002_create_translation_memory.sql
- [ ] T056 [US2] Create full-text search indexes on TM source text in database/migrations/002_create_translation_memory.sql
- [ ] T057 [US2] Implement TM search service with exact and fuzzy matching in src/entities/translation-memory/api/tm-search.ts
- [ ] T058 [US2] Create TM search API endpoint POST /api/translation-memory/search in src/app/api/translation-memory/search/route.ts
- [ ] T059 [US2] Create add TM entry API endpoint POST /api/translation-memory in src/app/api/translation-memory/route.ts
- [ ] T060 [US2] Integrate TM matching into translation suggestion flow in src/features/translation-editor/
- [ ] T061 [US2] Create TM matching feature in src/features/tm-matching/
- [ ] T062 [US2] Update translation suggestion API to include TM matches in src/app/api/segments/[id]/suggestions/route.ts
- [ ] T063 [US2] Implement automatic TM storage when segment is approved in src/entities/segment/api/segment-service.ts
- [ ] T064 [US2] Create TM match display UI component in src/entities/translation-memory/ui/tm-match-display.tsx
- [ ] T065 [US2] Update suggestion panel to show TM matches with match percentages in src/shared/ui/suggestion-panel/
- [ ] T066 [US2] Add TM match quality indicators (exact, fuzzy percentage) to UI in src/features/tm-matching/
- [ ] T067 [US2] Implement TM match ranking by relevance in src/entities/translation-memory/api/tm-search.ts
- [ ] T068 [US2] Update translation workspace to highlight TM matches in src/widgets/translation-workspace/

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently. TM matching and storage functionality is complete.

---

## Phase 5: User Story 3 - Terminology Management and Validation (Priority: P2)

**Goal**: Enable the system to highlight terminology matches and violations, ensuring consistent use of approved terms across the translation.

**Independent Test**: Create a terminology database, upload a document, verify that term matches are highlighted, check that violations are flagged, and confirm that corrections update the translation.

### Implementation for User Story 3

- [ ] T069 [US3] Create TerminologyEntry entity model in src/entities/terminology/model/terminology-entry.ts
- [ ] T070 [US3] Create database table for TerminologyEntry in database/migrations/003_create_terminology.sql
- [ ] T071 [US3] Create indexes on terminology source term and language pair in database/migrations/003_create_terminology.sql
- [ ] T072 [US3] Implement terminology search service in src/entities/terminology/api/terminology-search.ts
- [ ] T073 [US3] Create terminology search API endpoint POST /api/terminology/search in src/app/api/terminology/search/route.ts
- [ ] T074 [US3] Create add terminology entry API endpoint POST /api/terminology in src/app/api/terminology/route.ts
- [ ] T075 [US3] Implement terminology matching service in src/entities/terminology/api/terminology-matcher.ts
- [ ] T076 [US3] Implement terminology violation detection service in src/entities/terminology/api/terminology-validator.ts
- [ ] T077 [US3] Create terminology validation feature in src/features/terminology-validation/
- [ ] T078 [US3] Integrate terminology matching into segment display in src/entities/segment/ui/
- [ ] T079 [US3] Create terminology match highlight UI component in src/entities/terminology/ui/term-highlight.tsx
- [ ] T080 [US3] Create terminology violation flag UI component in src/entities/terminology/ui/violation-flag.tsx
- [ ] T081 [US3] Implement real-time terminology validation during translation editing in src/features/translation-editor/
- [ ] T082 [US3] Update translation editor to show suggested terms from terminology database in src/features/translation-editor/
- [ ] T083 [US3] Implement terminology violation correction flow in src/features/terminology-validation/
- [ ] T084 [US3] Create add new term UI component in src/entities/terminology/ui/add-term-form.tsx
- [ ] T085 [US3] Update translation workspace to display terminology matches and violations in src/widgets/translation-workspace/

**Checkpoint**: At this point, User Stories 1, 2, AND 3 should all work independently. Terminology management and validation functionality is complete.

---

## Phase 6: User Story 4 - Automated Quality Assurance Checks (Priority: P3)

**Goal**: Enable the system to run automated quality checks before export, identifying terminology violations, consistency issues, and missing translations.

**Independent Test**: Complete a translation with intentional errors (missing translations, terminology violations, inconsistent terms), run QA checks, verify that all issues are identified with clear explanations, and confirm that corrections resolve the issues.

### Implementation for User Story 4

- [ ] T086 [US4] Create QAIssue entity model in src/entities/qa/model/qa-issue.ts
- [ ] T087 [US4] Create database table for QAIssue in database/migrations/004_create_qa_issues.sql
- [ ] T088 [US4] Implement QA terminology violation checker in src/entities/qa/api/checkers/terminology-checker.ts
- [ ] T089 [US4] Implement QA consistency checker in src/entities/qa/api/checkers/consistency-checker.ts
- [ ] T090 [US4] Implement QA missing translation checker in src/entities/qa/api/checkers/missing-translation-checker.ts
- [ ] T091 [US4] Create QA check orchestrator service in src/entities/qa/api/qa-checker.ts
- [ ] T092 [US4] Create run QA check API endpoint POST /api/documents/[id]/qa/check in src/app/api/documents/[id]/qa/check/route.ts
- [ ] T093 [US4] Create QA checks feature in src/features/qa-checks/
- [ ] T094 [US4] Create QA report widget in src/widgets/qa-report/
- [ ] T095 [US4] Implement QA issue display with segment references in src/widgets/qa-report/
- [ ] T096 [US4] Implement navigation from QA issue to segment in src/widgets/qa-report/
- [ ] T097 [US4] Create QA issue detail component in src/entities/qa/ui/qa-issue-detail.tsx
- [ ] T098 [US4] Implement QA issue resolution tracking in src/entities/qa/api/qa-service.ts
- [ ] T099 [US4] Update export feature to check QA status before allowing export in src/features/export/
- [ ] T100 [US4] Create QA summary display component in src/widgets/qa-report/

**Checkpoint**: At this point, User Stories 1, 2, 3, AND 4 should all work independently. QA check functionality is complete.

---

## Phase 7: User Story 5 - Translation Versioning and Audit Trail (Priority: P3)

**Goal**: Enable the system to maintain version history of translations and track all decisions (approvals, rejections, edits) for quality review and future improvements.

**Independent Test**: Make multiple edits to segments, approve and reject suggestions, verify that all changes are logged with timestamps and user actions, view version history, and confirm that previous versions can be restored.

### Implementation for User Story 5

- [ ] T101 [US5] Create TranslationVersion entity model in src/entities/segment/model/translation-version.ts
- [ ] T102 [US5] Create AuditLogEntry entity model in src/shared/lib/audit/audit-log-entry.ts
- [ ] T103 [US5] Create database tables for TranslationVersion and AuditLogEntry in database/migrations/005_create_versioning_audit.sql
- [ ] T104 [US5] Implement event sourcing pattern for version history in src/entities/segment/api/version-service.ts
- [ ] T105 [US5] Implement audit logging service in src/shared/lib/audit/audit-logger.ts
- [ ] T106 [US5] Create get segment versions API endpoint GET /api/segments/[id]/versions in src/app/api/segments/[id]/versions/route.ts
- [ ] T107 [US5] Create restore version API endpoint POST /api/segments/[id]/versions/[versionId]/restore in src/app/api/segments/[id]/versions/[versionId]/restore/route.ts
- [ ] T108 [US5] Integrate version creation on segment edit in src/entities/segment/api/segment-service.ts
- [ ] T109 [US5] Integrate audit logging on all translation decisions in src/entities/segment/api/segment-service.ts
- [ ] T110 [US5] Create version history UI component in src/entities/segment/ui/version-history.tsx
- [ ] T111 [US5] Create audit trail UI component in src/shared/ui/audit-trail/
- [ ] T112 [US5] Implement version restore functionality in src/features/translation-editor/
- [ ] T113 [US5] Create audit log query API endpoint GET /api/audit-logs in src/app/api/audit-logs/route.ts
- [ ] T114 [US5] Update translation editor to show version history in src/features/translation-editor/
- [ ] T115 [US5] Implement audit log filtering and search in src/shared/ui/audit-trail/

**Checkpoint**: At this point, all user stories should be independently functional. Versioning and audit trail functionality is complete.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T116 [P] Implement comprehensive error handling across all API endpoints
- [ ] T117 [P] Add loading states and skeletons to all UI components
- [ ] T118 [P] Implement responsive design for mobile devices
- [ ] T119 [P] Optimize bundle size and implement code splitting
- [ ] T120 [P] Implement virtual scrolling for large segment lists in src/widgets/translation-workspace/
- [ ] T121 [P] Add caching for TM matches and terminology lookups
- [ ] T122 [P] Implement debounced auto-save for better performance
- [ ] T123 [P] Add comprehensive ARIA labels and keyboard navigation
- [ ] T124 [P] Implement optimistic UI updates for better UX
- [ ] T125 [P] Add performance monitoring and analytics
- [ ] T126 [P] Create comprehensive documentation in docs/
- [ ] T127 [P] Run quickstart.md validation scenarios
- [ ] T128 [P] Security hardening: input validation, SQL injection prevention, XSS protection
- [ ] T129 [P] Implement database connection pooling and query optimization
- [ ] T130 [P] Add comprehensive logging for debugging and monitoring

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Phase 8)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories. This is the MVP.
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - Integrates with US1 (uses Segment entity) but should be independently testable
- **User Story 3 (P2)**: Can start after Foundational (Phase 2) - Integrates with US1 (uses Segment entity) but should be independently testable
- **User Story 4 (P3)**: Can start after Foundational (Phase 2) - Integrates with US1, US2, US3 but should be independently testable
- **User Story 5 (P3)**: Can start after Foundational (Phase 2) - Integrates with US1 (uses Segment entity) but should be independently testable

### Within Each User Story

- Models before services
- Services before endpoints
- API endpoints before UI components
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members
- Polish phase tasks marked [P] can all run in parallel

---

## Parallel Example: User Story 1

```bash
# Launch all entity models in parallel:
Task: "Create Document entity model in src/entities/document/model/document.ts"
Task: "Create Segment entity model in src/entities/segment/model/segment.ts"

# Launch all API endpoints in parallel (after models and services):
Task: "Create document upload API endpoint POST /api/documents"
Task: "Create document list API endpoint GET /api/documents"
Task: "Create segments list API endpoint GET /api/documents/[id]/segments"

# Launch all UI components in parallel (after API endpoints):
Task: "Create Document entity UI components in src/entities/document/ui/"
Task: "Create Segment entity UI components in src/entities/segment/ui/"
Task: "Create document upload feature in src/features/document-upload/"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently using quickstart.md Scenario 1
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Add User Story 4 → Test independently → Deploy/Demo
6. Add User Story 5 → Test independently → Deploy/Demo
7. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1 (MVP)
   - Developer B: User Story 2 (can start after US1 models complete)
   - Developer C: User Story 3 (can start after US1 models complete)
   - Developer D: User Story 4 (can start after US1, US2, US3 complete)
   - Developer E: User Story 5 (can start after US1 models complete)
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
- Follow FSD architecture: shared → entities → features → widgets → pages
- All file paths use TypeScript (.ts, .tsx) extensions
- Database migrations should be versioned and reversible

