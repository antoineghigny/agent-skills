# Example — DOC - Multiple Download functionality

This is a real-world example of a complete Technical Analysis for a bulk download feature. It demonstrates the expected format and level of detail.

## RfC Summary

There is a requirement in O3CI Supporting Documents for "Multiple Download" option in the DMS component, allowing users to select several supporting documents and download them as a single zip file. Upon clicking "Multiple Download," the system should automatically compress the selected files into a zip and save them to the user's default Downloads folder. "Select all" option should also be available.

---

## Technical Analysis

### OpenAPI

- Add `POST /documents/bulk-download` (operationId: `bulkDownloadDocuments`). Request body: list of `DocumentDownloadRequest` objects. Response 200 returns `application/zip` (defined as `type: string, format: binary` to support streaming in generated clients).

- Extend `ValidationProperties` : add `maxDownloadFiles` (int) and `maxDownloadTotalSize` (number, bytes) to the API model so the frontend can read the configured limits.

### Backend

- **FileValidationProperties** : add `maxDownloadFiles` (int, default 20) and `maxDownloadTotalSize` (DataSize, default 25MB). Defaults defined in `@ConfigurationProperties`; no mandatory `application.yml` entries required unless overridden by config server.

- **DMSErrorCode** : add `TOO_MANY_FILES_REQUESTED` and `BULK_DOWNLOAD_SIZE_LIMIT_EXCEEDED`.

- **ValidationService.createValidationProperties()** : populate `maxDownloadFiles` and `maxDownloadTotalSize`.

- **DocumentReducedView** : add `Long fileSize` field. Update the constructor and the JPQL in `DocumentRepository.findDocumentsByUidIn()` to select `d.fileSize`.

- **DocumentManagementService** : add `processBulkDownload(List<String> documentUids): InputStreamResource`

- **DocumentManagementServiceImpl** :
  - Fetch documents via `documentRepository.findDocumentsByUidIn(uids)`
  - Validate count <= `maxDownloadFiles` (fail-fast)
  - Validate total fileSize <= `maxDownloadTotalSize` (fail-fast)
  - Create ZIP archive via streaming (`PipedOutputStream` / `PipedInputStream` pattern, similar to `processArchiveExport`). The ZIP creation and S3 object fetching must be executed in a separate background thread (ex: `CompletableFuture`) to prevent deadlocks and allow the main thread to immediately return the `InputStreamResource` to Spring.
  - Handle filename collisions during ZIP entry creation

- **DocumentManagementController** : expose POST endpoint, extract plain UIDs from incoming `DocumentDownloadRequest` list, delegate to service, return ZIP with `Content-Disposition: attachment` header.

### Infrastructure

- **API Gateway Terraform**: apply the same rate limiting configuration as the existing single document download endpoint for `/documents/bulk-download`.

### Frontend library

- **DmsTableComponent** : add `@Input() enableBulkDownload`, `selectedRows: Set<number>`, methods `toggleRowSelection(index)`, `toggleSelectAll()`, `isAllSelected()`, `isDownloadDisabled()`, `bulkDownload()`. Fetch `maxDownloadFiles` and `maxDownloadTotalSize` from `ValidationProperties`. Display `bulkDownloadError` inline when `ERROR_CODE` is `TOO_MANY_FILES_REQUESTED` or `BULK_DOWNLOAD_SIZE_LIMIT_EXCEEDED`.

- **dms-table.component.html** : add checkbox column gated by `enableBulkDownload`, download button with `[disabled]` and tooltip showing limits (max files + max size). Show inline `eui-feedback-message` when selectedCount exceeds `maxDownloadFiles`. Show inline `eui-feedback-message` when the backend returns `BULK_DOWNLOAD_SIZE_LIMIT_EXCEEDED`. Disable checkboxes and show the button with a spinner while download is in progress.

- **DmsService** : add `bulkDownloadDocuments(uidWithTokens: string[])` calling `bulkDownloadDocuments()` on the API service. The service does not catch errors, `HttpErrorResponse` propagates to both the interceptor and the component. In the component error handler, known `ERROR_CODE` values are read from the response and displayed inline. Unknown errors are left to the Generic Portal growl via `HttpErrorHandlingInterceptor`.

### i18n keys

```json
"dms.tooltip.downloadSelected": "Download selected files"
"dms.tooltip.downloadLimits": "Maximum {{max}} files"
"dms.error.tooManyFilesRequested": "The amount of selected files exceeds the allowed limit of {{max}} files."
"dms.error.bulkDownloadSizeLimitExceeded": "The total size of selected files exceeds the allowed limit of {{size}} MB."
```

### Refactoring

- Decompose `DmsTableComponent` (424 lines) into smaller components:
  - **DmsUploadDialogComponent** : extract upload/edit dialog logic (fileForm, editForm, progress, validation properties fetching, upload orchestration)
  - **DmsConfirmDialogComponent** : replace callback-based confirmation dialog with a presentational component emitting confirmed/dismissed events
  - **DmsTableComponent** : keep as orchestrator — CVA contract, table display, row actions, row state management

### Testing

- Build-time tests (unit + integration).
- System tests: E2E multi-document download; rate limiting validation.
- Performance tests: mix single and multi downloads (6:1 ratio), target P99 < 15s for multi-download.

### Documentation impact

- UIGD
- HRZ GUIS
- DEV guidelines - Document Management
- ACS and Architecture Overview
- Performance and system test scenarios

---

## Acceptance Criteria

AC1. Given bulk download is enabled, when the table loads, then checkboxes are displayed in each row and a "Select All" checkbox is displayed in the table header.
AC2. Given the user clicks "Select All" when no rows are selected, then all rows become selected and the download button is enabled.
AC3. Given the user clicks "Select All" when all rows are selected, then all rows become unselected and the download button becomes disabled.
AC4. Given the user has selected documents, when the count exceeds the configured limit, then the download button is disabled and a message indicates the limit has been reached.
AC5. Given the user clicks download with a valid selection, when the backend processes the request, then it validates the configured limits before producing the archive and returns a ZIP containing the documents.
AC6. Given the user sends a bulk download request, when the total size exceeds the configured limit, then the backend returns an error and no ZIP is produced.
AC7. Given the user sends a bulk download request, when the document count exceeds the configured limit, then the backend returns an error and no ZIP is produced.
AC8. Given the ZIP creation begins, when two documents have the same filename, then the names are adjusted to ensure uniqueness within the archive.
AC9. Given the user calls the bulk download endpoint, when the rate limit is exceeded, then the gateway returns an appropriate error.
AC10. Given the frontend calls the validation properties endpoint, when the response is received, then it includes the configured limits for bulk download.
