# Research: CAT-Based Automatic Translation Application

**Date**: 2025-01-27  
**Feature**: 001-cat-translation-app

## Technical Decisions

### Database Selection

**Decision**: PostgreSQL for production, SQLite for development/testing

**Rationale**: 
- PostgreSQL provides robust support for full-text search (needed for TM matching)
- JSON/JSONB support for flexible document structure storage
- ACID compliance ensures data integrity (Constitution Principle V)
- Scalability for large documents and concurrent users
- SQLite for local development reduces setup complexity

**Alternatives considered**:
- MongoDB: Rejected due to weaker consistency guarantees and less mature full-text search
- MySQL: Rejected due to limited JSON support and full-text search capabilities
- In-memory storage: Rejected due to data persistence requirements

### State Management

**Decision**: Zustand for global state management

**Rationale**:
- Lightweight and simple API, aligns with "avoid premature optimization" (Constitution Development Guidelines)
- Better TypeScript support out of the box
- Less boilerplate than MobX
- Sufficient for translation workflow state, document state, and UI state
- Easy to integrate with React hooks

**Alternatives considered**:
- MobX: More powerful but adds complexity; may be overkill for initial implementation
- Redux Toolkit: More boilerplate, Zustand is simpler for this use case
- Context API: Rejected for complex state management needs across features

### AI Translation Service Integration

**Decision**: Abstract translation service interface with pluggable providers

**Rationale**:
- Aligns with Constitution Principle III (Modular and Extensible Design)
- Allows switching between providers (OpenAI, Google Translate API, custom models)
- Supports explainability requirements (confidence scores, source references)
- Language-agnostic implementation

**Implementation approach**:
- Create translation service interface
- Implement adapter pattern for different providers
- Each provider must return: translation text, confidence score, explanation
- Provider selection via configuration

**Alternatives considered**:
- Direct integration with single provider: Rejected - violates modularity principle
- Client-side only translation: Rejected - requires model deployment, violates privacy principle

### Document Parsing and Segmentation

**Decision**: Server-side parsing with format-specific parsers

**Rationale**:
- Supports multiple formats (DOCX, XLSX, HTML, TXT) as per FR-001
- Preserves formatting and structure (FR-019)
- Segmentation logic centralized and testable
- Language-agnostic segmentation (sentence/paragraph based)

**Implementation approach**:
- Use libraries: `mammoth` for DOCX, `xlsx` for XLSX, `cheerio` for HTML
- Segmentation: sentence-based with configurable rules
- Store original formatting metadata for export

**Alternatives considered**:
- Client-side parsing: Rejected - large files would impact browser performance
- Format-specific tools: Accepted - necessary for format support

### Translation Memory Storage and Matching

**Decision**: PostgreSQL with full-text search and similarity algorithms

**Rationale**:
- PostgreSQL pg_trgm extension provides fuzzy matching
- Full-text search for exact matches
- Supports Constitution Principle V (Data Integrity and Linguistic Consistency)
- Scalable for large TM databases

**Implementation approach**:
- Store TM entries with source text, target text, language pair
- Use pg_trgm for fuzzy matching (similarity percentage)
- Index source text for fast lookups
- Cache frequently used matches

**Alternatives considered**:
- External TM server: Rejected - adds complexity, violates simplicity principle
- In-memory TM: Rejected - doesn't scale, data loss risk

### Terminology Database

**Decision**: PostgreSQL with JSONB for flexible term attributes

**Rationale**:
- Supports complex term metadata (domain, context, usage rules)
- Fast lookups with indexed JSONB fields
- Aligns with Constitution Principle VI (Language-Agnostic Architecture)
- Supports term relationships and hierarchies

**Implementation approach**:
- Store terms with source, target, domain, context, rules
- Index on source term and language pair
- Support term variants and synonyms
- Real-time validation during translation

### Quality Assurance Implementation

**Decision**: Rule-based QA checks with configurable rules

**Rationale**:
- Supports Constitution Principle II (Explainability) - rules are transparent
- Modular design (Principle III) - QA checks are separate components
- Fast execution without external dependencies
- Customizable for different quality standards

**Implementation approach**:
- Terminology violation checker
- Consistency checker (same source = same target)
- Missing translation detector
- Configurable rule sets per project/domain

**Alternatives considered**:
- AI-based QA: Rejected - less explainable, violates Principle II
- External QA service: Rejected - adds dependency, privacy concerns

### Versioning and Audit Trail

**Decision**: Event sourcing pattern for translation history

**Rationale**:
- Supports Constitution Principle VII (Reproducibility and Auditability)
- Complete history of all changes
- Can reconstruct any version
- Supports analytics and learning

**Implementation approach**:
- Store events: segment_created, segment_edited, segment_approved, suggestion_accepted, suggestion_rejected
- Each event contains: timestamp, user, action, segment_id, previous_value, new_value, context
- Query events to reconstruct versions
- Archive old events for performance

**Alternatives considered**:
- Simple version table: Rejected - doesn't capture full context
- Git-like versioning: Rejected - too complex for this use case

### Security and Privacy

**Decision**: Encryption at rest and in transit, role-based access control

**Rationale**:
- Supports Constitution Principle VIII (Privacy by Design)
- Protects sensitive translation data
- Compliance with data protection regulations

**Implementation approach**:
- TLS for data in transit
- Database encryption at rest
- User authentication (NextAuth.js recommended)
- Document-level access control
- Audit logging for data access

### Performance Optimization

**Decision**: Incremental loading, virtualization, and caching

**Rationale**:
- Support large documents (50,000 words = thousands of segments)
- Maintain responsive UI
- Aligns with success criteria (SC-005)

**Implementation approach**:
- Virtual scrolling for segment list (react-window)
- Lazy load segments as user scrolls
- Cache TM matches and terminology lookups
- Debounce auto-save
- Optimistic UI updates

## Unresolved Questions

None - all NEEDS CLARIFICATION items resolved.

## References

- Next.js 14 Documentation: https://nextjs.org/docs
- FSD Architecture: https://feature-sliced.design/
- PostgreSQL Full-Text Search: https://www.postgresql.org/docs/current/textsearch.html
- PostgreSQL pg_trgm: https://www.postgresql.org/docs/current/pgtrgm.html
- Zustand: https://github.com/pmndrs/zustand
- NextAuth.js: https://next-auth.js.org/

