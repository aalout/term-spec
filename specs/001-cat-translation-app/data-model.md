# Data Model: CAT-Based Automatic Translation Application

**Date**: 2025-01-27  
**Feature**: 001-cat-translation-app

## Overview

This document defines the core data entities and their relationships for the CAT translation application. All entities support the language-agnostic architecture principle and maintain data integrity requirements.

## Core Entities

### Document

Represents a source document uploaded for translation.

**Attributes**:
- `id`: Unique identifier (UUID)
- `name`: Original filename
- `format`: File format (docx, xlsx, txt, html, etc.)
- `sourceLanguage`: Source language code (ISO 639-1)
- `targetLanguage`: Target language code (ISO 639-1)
- `languagePair`: Combined language pair identifier (e.g., "en-ru")
- `status`: Document status (uploaded, processing, ready, translating, completed, exported)
- `uploadedAt`: Timestamp of upload
- `uploadedBy`: User ID who uploaded the document
- `fileSize`: Original file size in bytes
- `segmentCount`: Total number of segments
- `metadata`: Additional document metadata (JSONB)
  - `encoding`: File encoding
  - `structure`: Document structure (sections, headers, etc.)
  - `formatting`: Formatting preservation data

**Relationships**:
- Has many Segments
- Has many TranslationVersions (through Segments)
- Belongs to User (uploadedBy)

**Validation Rules**:
- `sourceLanguage` and `targetLanguage` must be valid ISO 639-1 codes
- `format` must be in supported formats list
- `status` transitions: uploaded → processing → ready → translating → completed → exported

**State Transitions**:
```
uploaded → processing → ready → translating → completed
                                    ↓
                                 exported
```

### Segment

Represents a translatable unit within a document.

**Attributes**:
- `id`: Unique identifier (UUID)
- `documentId`: Reference to parent Document
- `segmentNumber`: Sequential number within document
- `sourceText`: Original source text
- `targetText`: Translated text (nullable until translated)
- `status`: Segment status (untranslated, in-progress, approved, rejected)
- `position`: Position in document (line/paragraph number)
- `formatting`: Formatting metadata (bold, italic, etc.) - JSONB
- `createdAt`: Timestamp of creation
- `updatedAt`: Timestamp of last update
- `approvedAt`: Timestamp of approval (nullable)
- `approvedBy`: User ID who approved (nullable)

**Relationships**:
- Belongs to Document
- Has many TranslationSuggestions
- Has many TranslationVersions
- Has many QAIssues

**Validation Rules**:
- `sourceText` cannot be empty
- `status` must be one of: untranslated, in-progress, approved, rejected
- `targetText` required when status is approved
- `segmentNumber` must be unique within document

**State Transitions**:
```
untranslated → in-progress → approved
                      ↓
                  rejected → in-progress
```

### TranslationMemoryEntry

Represents a stored source-target translation pair for reuse.

**Attributes**:
- `id`: Unique identifier (UUID)
- `sourceText`: Source text (normalized)
- `targetText`: Target text
- `languagePair`: Language pair (e.g., "en-ru")
- `domain`: Optional domain/category
- `createdAt`: Timestamp of creation
- `createdBy`: User ID who created the entry
- `usageCount`: Number of times this entry was used
- `qualityScore`: Quality score (0-100, based on approval rate)
- `lastUsedAt`: Timestamp of last usage
- `metadata`: Additional metadata (JSONB)
  - `context`: Context where translation was used
  - `project`: Project identifier
  - `tags`: Tags for categorization

**Relationships**:
- Belongs to User (createdBy)
- Used by many Segments (through matches)

**Validation Rules**:
- `sourceText` and `targetText` cannot be empty
- `languagePair` must be valid format
- `qualityScore` must be between 0 and 100
- `sourceText` should be normalized (trimmed, lowercased for matching)

**Indexes**:
- Full-text index on `sourceText` for fast matching
- Index on `languagePair` for filtering
- Index on `usageCount` and `qualityScore` for ranking

### TerminologyEntry

Represents an approved term and its translation.

**Attributes**:
- `id`: Unique identifier (UUID)
- `sourceTerm`: Source language term
- `targetTerm`: Target language term
- `languagePair`: Language pair (e.g., "en-ru")
- `domain`: Domain/category (e.g., "medical", "legal", "technical")
- `context`: Usage context or example
- `usageRules`: Rules for term usage (JSONB)
  - `caseSensitive`: Boolean
  - `exactMatch`: Boolean (exact match only vs. partial)
  - `forbiddenVariants`: Array of forbidden variants
- `createdAt`: Timestamp of creation
- `createdBy`: User ID who created the entry
- `updatedAt`: Timestamp of last update
- `status`: Entry status (active, deprecated)

**Relationships**:
- Belongs to User (createdBy)
- Referenced by many Segments (for validation)

**Validation Rules**:
- `sourceTerm` and `targetTerm` cannot be empty
- `languagePair` must be valid format
- `status` must be active or deprecated
- Terms should be normalized for matching (based on usageRules)

**Indexes**:
- Index on `sourceTerm` and `languagePair` for fast lookups
- Index on `domain` for filtering

### TranslationSuggestion

Represents an AI-generated or TM-matched translation proposal.

**Attributes**:
- `id`: Unique identifier (UUID)
- `segmentId`: Reference to Segment
- `suggestedText`: Suggested translation text
- `source`: Suggestion source (ai, tm_exact, tm_fuzzy)
- `confidenceScore`: Confidence score (0-100)
- `matchPercentage`: Match percentage for TM suggestions (0-100, nullable)
- `explanation`: Explanation of suggestion (JSONB)
  - `reasoning`: Why this suggestion was made
  - `sourceReferences`: References to source (TM entry ID, AI model info)
  - `termMatches`: Matched terminology entries
- `createdAt`: Timestamp of creation
- `status`: Suggestion status (pending, accepted, rejected)

**Relationships**:
- Belongs to Segment
- References TranslationMemoryEntry (if source is tm_exact or tm_fuzzy)
- References TerminologyEntry (through explanation.termMatches)

**Validation Rules**:
- `suggestedText` cannot be empty
- `source` must be one of: ai, tm_exact, tm_fuzzy
- `confidenceScore` must be between 0 and 100
- `matchPercentage` required if source is tm_exact or tm_fuzzy

### QAIssue

Represents a quality assurance problem identified in translations.

**Attributes**:
- `id`: Unique identifier (UUID)
- `segmentId`: Reference to Segment
- `issueType`: Type of issue (terminology_violation, consistency_error, missing_translation, format_error)
- `severity`: Issue severity (error, warning, info)
- `message`: Human-readable issue description
- `suggestedResolution`: Suggested fix (nullable)
- `detectedAt`: Timestamp of detection
- `resolvedAt`: Timestamp of resolution (nullable)
- `resolvedBy`: User ID who resolved (nullable)
- `metadata`: Additional issue data (JSONB)
  - `violatedTerm`: Term that was violated
  - `correctTerm`: Correct term to use
  - `inconsistentSegments`: Array of segment IDs with inconsistencies

**Relationships**:
- Belongs to Segment
- References TerminologyEntry (if issueType is terminology_violation)

**Validation Rules**:
- `issueType` must be valid type
- `severity` must be error, warning, or info
- `message` cannot be empty
- `resolvedAt` and `resolvedBy` must both be set or both be null

### TranslationVersion

Represents a historical state of a segment translation.

**Attributes**:
- `id`: Unique identifier (UUID)
- `segmentId`: Reference to Segment
- `versionNumber`: Sequential version number
- `translationText`: Translation text at this version
- `timestamp`: Timestamp of this version
- `changedBy`: User ID who made the change
- `changeDescription`: Description of change (nullable)
- `changeType`: Type of change (created, edited, approved, rejected)
- `previousVersionId`: Reference to previous version (nullable)
- `metadata`: Additional version data (JSONB)
  - `suggestionId`: Suggestion that was used (if applicable)
  - `editDiff`: Diff from previous version

**Relationships**:
- Belongs to Segment
- Belongs to User (changedBy)
- References TranslationSuggestion (if applicable)

**Validation Rules**:
- `versionNumber` must be sequential within segment
- `translationText` cannot be empty
- `changeType` must be valid type
- `previousVersionId` must reference valid version or be null

### AuditLogEntry

Represents a logged translation decision or action.

**Attributes**:
- `id`: Unique identifier (UUID)
- `timestamp`: Timestamp of action
- `userId`: User ID who performed action
- `actionType`: Type of action (approve, reject, edit, create, delete, export)
- `entityType`: Type of entity (segment, document, tm_entry, term_entry)
- `entityId`: ID of affected entity
- `decisionContext`: Context of decision (JSONB)
  - `suggestionId`: Suggestion that was acted upon
  - `reason`: Reason for decision (nullable)
  - `previousValue`: Previous value (if applicable)
  - `newValue`: New value (if applicable)
- `metadata`: Additional audit data (JSONB)
  - `ipAddress`: User IP address
  - `userAgent`: User agent string
  - `sessionId`: Session identifier

**Relationships**:
- Belongs to User (userId)
- References various entities through entityType and entityId

**Validation Rules**:
- `actionType` must be valid type
- `entityType` must be valid type
- `entityId` cannot be null
- `timestamp` must be current or past

**Indexes**:
- Index on `timestamp` for chronological queries
- Index on `userId` and `timestamp` for user activity queries
- Index on `entityType` and `entityId` for entity history queries

## Entity Relationships Diagram

```
User
  ├── Documents (uploadedBy)
  ├── TranslationMemoryEntries (createdBy)
  ├── TerminologyEntries (createdBy)
  ├── TranslationVersions (changedBy)
  └── AuditLogEntries (userId)

Document
  └── Segments (documentId)

Segment
  ├── TranslationSuggestions (segmentId)
  ├── TranslationVersions (segmentId)
  └── QAIssues (segmentId)

TranslationSuggestion
  └── TranslationMemoryEntry (if source is TM)

QAIssue
  └── TerminologyEntry (if issueType is terminology_violation)

TranslationVersion
  └── TranslationSuggestion (if applicable)
```

## Data Integrity Constraints

1. **Referential Integrity**: All foreign keys must reference valid entities
2. **Language Pair Consistency**: Document language pair must match TM and Terminology entries used
3. **Version Sequencing**: Translation versions must be sequential within segment
4. **Status Transitions**: Entity status changes must follow defined state machines
5. **Data Normalization**: Source texts in TM should be normalized for matching
6. **Audit Trail Completeness**: All user actions must be logged in AuditLogEntry

## Performance Considerations

1. **Indexing Strategy**:
   - Full-text indexes on source texts for TM matching
   - Composite indexes on (languagePair, sourceText) for fast lookups
   - Indexes on status fields for filtering

2. **Caching Strategy**:
   - Cache frequently accessed TM entries
   - Cache terminology lookups
   - Cache document metadata

3. **Partitioning Strategy**:
   - Partition AuditLogEntry by timestamp (monthly partitions)
   - Consider partitioning TranslationVersions by documentId for large documents

4. **Query Optimization**:
   - Use pagination for large result sets
   - Lazy load relationships
   - Batch operations for bulk updates

