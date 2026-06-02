# Example Technical Analysis — CBAM-11303

This is a reference example of a complete Technical Analysis produced by this skill.

## RfC

**CBAM-11303** — Compute and store file hash for forensic analysis and traceability.  
SHA-256 hashing and audit logging. NIST SP 800-53 AU-10.

---

## Technical Analysis

### OpenAPI

- **document-synchronization-event.yaml** : add `sha256Hash` (type: string) to `DocumentCreatedNotificationEvent` properties. The field is optional (not added to the `required` list) to maintain backward compatibility with older compartments that do not publish it.

### Backend

- **Document.java** : add `sha256Hash` field (`String`, nullable, `@Column(name = "SHA256_HASH", updatable = false, length = 64)`).
- **DocumentReducedView** : add `sha256Hash` field. Update constructor and JPQL.
- **DocumentMapper** : add `@Mapping` for `sha256Hash` in both directions.
- **DocumentManagementServiceImpl** :
  - `uploadDocument()` : wrap raw `InputStream` with `DigestInputStream` (SHA-256) **before** `BufferedInputStream`. After `putObject`, compute hex digest, set `record.setSha256Hash()`, emit structured INFO audit log.
  - `processArchiveExport()` : wrap `PipedInputStream` with `DigestInputStream` before `putObject`. Compute hex digest after upload.
- **Flyway migration** : `ALTER TABLE DOCUMENT ADD SHA256_HASH VARCHAR2(64 CHAR);`

### Testing

- Unit tests: assert `sha256Hash` populated after upload/archive export.
- Integration tests: verify stored hash matches recomputation from downloaded file.
- Performance tests: re-baseline upload latency (target ≤ 105% of pre-implementation).

### Documentation Impact

- UIGD, HRZ GUIS, DEV guidelines, ACS, Performance scenarios

---

## Acceptance Criteria

AC1. Given a document is uploaded, when the upload completes, then a SHA-256 hash is computed inline and persisted.  
AC2. Given an archive export is generated, when the ZIP upload completes, then a SHA-256 hash is computed inline and persisted.  
AC3. Given the existing MinIO ETag mechanism, when downloads or archive exports occur, then `matchETag` validation continues unchanged.  
AC4. Given a SHA-256 hash is stored, when any operation occurs, then the hash remains immutable.  
AC5. Given upload or archive export succeeds, when the hash is computed, then a structured INFO audit log is emitted.  
AC6. Given Kafka `DocumentCreatedNotificationEvent` is produced, when received by another compartment, then optional `sha256Hash` is persisted; null values handled gracefully.  
AC7. Given historical documents exist, when migration runs, then SHA-256 column remains null and system handles gracefully.  
AC8. Given system under performance load, when documents are uploaded concurrently, then p90 latency ≤ 105% of baseline.
