# Quickstart: CAT-Based Automatic Translation Application

**Date**: 2025-01-27  
**Feature**: 001-cat-translation-app

## Overview

This document provides test scenarios and integration examples for the CAT translation application. Use these scenarios to validate functionality during development and testing.

## Test Scenarios

### Scenario 1: Basic Translation Workflow (P1)

**Objective**: Validate core translation functionality without TM or terminology features.

**Steps**:
1. Upload a simple text document (TXT format, ~100 words, English → Russian)
2. Verify document is segmented correctly (segments displayed in UI)
3. Request AI translation for first segment
4. Verify translation suggestion appears with confidence score
5. Edit the suggested translation
6. Approve the edited segment
7. Repeat for 3-5 segments
8. Export document as DOCX
9. Verify exported document contains approved translations

**Expected Results**:
- Document uploads and processes successfully
- Segments are correctly identified and displayed
- AI suggestions appear with confidence scores and explanations
- Edited translations are saved
- Approved segments are marked correctly
- Exported document preserves formatting and contains translations

**Success Criteria**: All steps complete without errors. Exported document is readable and contains correct translations.

---

### Scenario 2: Translation Memory Integration (P2)

**Objective**: Validate TM matching and storage functionality.

**Prerequisites**: 
- Scenario 1 completed (some approved translations exist)
- TM entries created from Scenario 1

**Steps**:
1. Upload a new document with some segments matching previous translations
2. Verify TM matches are identified and displayed (exact and fuzzy)
3. View a segment with TM match
4. Verify match percentage and quality indicator are shown
5. Accept a TM exact match
6. Verify segment is automatically filled with TM translation
7. Edit a segment and approve it
8. Verify new translation is stored in TM
9. Upload another document with similar content
10. Verify new TM entry is used in suggestions

**Expected Results**:
- TM matches are identified for matching segments
- Match percentages are displayed correctly
- Exact matches can be accepted automatically
- Approved translations are stored in TM
- New documents use stored TM entries

**Success Criteria**: TM matching works correctly, entries are stored and reused.

---

### Scenario 3: Terminology Management (P2)

**Objective**: Validate terminology matching and validation.

**Prerequisites**:
- Terminology database with 5-10 entries (English → Russian, medical domain)

**Steps**:
1. Upload a document containing terminology entries
2. Verify terminology matches are highlighted in source segments
3. View a segment with terminology match
4. Verify suggested target term is displayed
5. Enter a translation using incorrect terminology
6. Verify terminology violation is flagged
7. Verify correct term suggestion is shown
8. Correct the translation with suggested term
9. Verify violation flag is removed
10. Add a new term to terminology database
11. Verify new term is available for future segments

**Expected Results**:
- Terminology matches are highlighted correctly
- Violations are detected and flagged
- Correct terms are suggested
- Corrections resolve violations
- New terms can be added and used

**Success Criteria**: Terminology validation works correctly, violations are caught and resolved.

---

### Scenario 4: Quality Assurance Checks (P3)

**Objective**: Validate automated QA functionality.

**Prerequisites**:
- Document with some translations completed
- Some intentional errors: missing translation, terminology violation, inconsistent term usage

**Steps**:
1. Complete translations for all segments (with some intentional errors)
2. Request QA check
3. Verify QA issues are identified
4. View QA report
5. Verify issues are categorized (terminology, consistency, missing)
6. Click on an issue
7. Verify navigation to relevant segment
8. Fix the issue
9. Re-run QA check
10. Verify resolved issue is no longer flagged
11. Export document after all issues resolved

**Expected Results**:
- QA check identifies all issues
- Issues are categorized correctly
- Navigation to segments works
- Fixes resolve issues
- Export is allowed after resolution

**Success Criteria**: QA checks identify issues correctly, fixes resolve problems.

---

### Scenario 5: Versioning and Audit Trail (P3)

**Objective**: Validate version history and audit logging.

**Steps**:
1. Edit a segment multiple times (3-4 edits)
2. View segment version history
3. Verify all versions are listed with timestamps
4. Verify change descriptions are shown
5. Select a previous version
6. Verify version is restored
7. Verify new version entry is created
8. Approve and reject some suggestions
9. View audit log
10. Verify all decisions are logged with context
11. Verify audit log is queryable by user, action type, entity

**Expected Results**:
- All edits create version entries
- Version history is complete
- Versions can be restored
- All decisions are logged
- Audit log is queryable

**Success Criteria**: Versioning and audit trail work correctly, all actions are traceable.

---

## Integration Examples

### Example 1: Document Upload and Processing

```typescript
// Upload document
const formData = new FormData();
formData.append('file', file);
formData.append('sourceLanguage', 'en');
formData.append('targetLanguage', 'ru');

const response = await fetch('/api/documents', {
  method: 'POST',
  body: formData
});

const document = await response.json();
// document.id, document.status, document.segmentCount
```

### Example 2: Get Translation Suggestions

```typescript
// Get suggestions for segment
const response = await fetch(`/api/segments/${segmentId}/suggestions`);
const suggestions = await response.json();

// suggestions: Array of TranslationSuggestion
// Each suggestion has: suggestedText, source, confidenceScore, explanation
```

### Example 3: Accept Translation Suggestion

```typescript
// Accept a suggestion
const response = await fetch(
  `/api/segments/${segmentId}/suggestions/${suggestionId}/accept`,
  { method: 'POST' }
);

const updatedSegment = await response.json();
// Segment now has targetText and status = 'approved'
```

### Example 4: Search Translation Memory

```typescript
// Search TM
const response = await fetch('/api/translation-memory/search', {
  method: 'POST',
  body: JSON.stringify({
    sourceText: 'Hello world',
    languagePair: 'en-ru',
    minMatchPercentage: 80
  })
});

const matches = await response.json();
// matches: Array of TranslationMemoryMatch with matchPercentage
```

### Example 5: Run QA Check

```typescript
// Run QA check
const response = await fetch(
  `/api/documents/${documentId}/qa/check`,
  { method: 'POST' }
);

const qaResult = await response.json();
// qaResult.issues: Array of QAIssue
// qaResult.summary: { total, errors, warnings, info }
```

## Performance Benchmarks

### Document Processing
- Small document (100 words, ~10 segments): < 2 seconds
- Medium document (1000 words, ~100 segments): < 10 seconds
- Large document (10,000 words, ~1000 segments): < 60 seconds

### Translation Suggestions
- AI translation per segment: < 3 seconds
- TM matching per segment: < 500ms
- Terminology lookup per segment: < 200ms

### UI Responsiveness
- Segment list rendering (100 segments): < 100ms
- Segment editor focus: < 50ms
- Suggestion panel update: < 200ms

## Edge Case Testing

### Large Document Handling
- Upload document with 50,000 words
- Verify segmentation completes
- Verify UI remains responsive (virtual scrolling)
- Verify export completes successfully

### Concurrent Editing
- Open same document in two browser tabs
- Make edits in both tabs
- Verify conflict resolution or last-write-wins behavior

### Network Failures
- Start translation, disconnect network
- Verify error handling
- Reconnect, verify auto-save recovery

### Format Support
- Test DOCX, XLSX, HTML, TXT formats
- Verify formatting preservation
- Verify export in all formats

## Validation Checklist

- [ ] All test scenarios pass
- [ ] Performance benchmarks met
- [ ] Edge cases handled gracefully
- [ ] Error messages are user-friendly
- [ ] UI is accessible (keyboard navigation, screen readers)
- [ ] All API endpoints return expected responses
- [ ] Data persistence works correctly
- [ ] Export preserves formatting

