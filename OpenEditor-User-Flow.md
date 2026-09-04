[← Back to OpenEditor Requirements Document](OpenEditor-Requirements-Document)

## Overview

This page shows how a user moves through OpenEditor, from accessing the system to downloading their processed manuscript.

OpenEditor will have a separate frontend for writers and members while sharing the existing Flask processing engine with CopyBot.

The frontend will use:

- Flask
- Jinja2
- Vanilla JavaScript
- HTML/CSS
- Railway for deployment

Access to OpenEditor will be handled through the existing WordPress and MemberPress membership system.

---

## Main User Flow

**Member logs into the existing website → opens OpenEditor → uploads their manuscript → OpenEditor checks the file → document is processed → user sees the processing status and loading carousel → results are shown → user reviews any changes or flagged issues → user downloads the updated manuscript → temporary files are removed.**

The user can then return to the upload page if they want to process another manuscript.

---

## User Flow Diagram

```mermaid
flowchart TD
    A[Member logs into WordPress] --> B{MemberPress access allowed?}

    B -->|No| C[Show login or access message]
    B -->|Yes| D[Open OpenEditor]

    D --> E[Upload manuscript]
    E --> F{Upload passes checks?}

    F -->|No| G[Show upload error]
    G --> E

    F -->|Yes| H[Start processing]

    H --> I[Show filename and processing status]
    I --> J[Show loading carousel]

    J --> K{User cancels?}

    K -->|Yes| L[Stop processing if supported]
    L --> E

    K -->|No| M{10 minute timeout reached?}

    M -->|Yes| N[Show timeout message]
    N --> E

    M -->|No| O[Processing finishes]

    O --> P{Any issues found?}

    P -->|Yes| Q[Show changes and flagged issues]
    P -->|No| R[Show successful results message]

    Q --> S[Download updated manuscript]
    R --> S

    S --> T{Process another manuscript?}

    T -->|Yes| U[Check current file has been downloaded]
    U --> E

    T -->|No| V[Finish and remove temporary files]
```

---

## 1. Access

Users should access OpenEditor through the organisation's existing WordPress and MemberPress system.

The user should not need to create another OpenEditor account.

If the user does not have the correct membership access, they should be shown a clear login or access message.

---

## 2. Upload Manuscript

The user can upload one manuscript at a time by dragging and dropping the file or browsing their computer.

Before processing starts, OpenEditor should check:

- The file is a supported Microsoft Word document
- The file is no larger than 20 MB
- The manuscript is no longer than around 15,000 words
- The file is a valid document
- Only one manuscript has been uploaded

If the file does not pass these checks, processing should not start.

The user should be shown a clear message explaining the problem.

For example:

> This file type is not supported. Please upload a Microsoft Word document.

or:

> This document is larger than the 20 MB upload limit.

---

## 3. Processing

Once the file passes the upload checks, OpenEditor starts processing the manuscript.

The processing screen should show:

- The name of the document being processed
- A loading or progress indicator
- A message showing that OpenEditor is still working
- A rotating carousel of article abstracts
- A Cancel option if it can be supported by the backend

The loading carousel gives the user something to look at while they wait and helps show that the system has not frozen.

---

## 4. Cancel and Timeout

### Cancel

If cancellation is technically possible, the user should be able to stop the current processing job.

After cancelling, the user should return to the upload page.

The exact way processing is stopped still needs to be confirmed with Dev.

### Timeout

Processing should have a timeout of around **10 minutes**.

If OpenEditor cannot finish within that time, the user should see a clear message instead of staying on the loading screen.

For example:

> OpenEditor was unable to finish processing your manuscript. Please try again.

---

## 5. Results

Once processing finishes, the user should always see a Results page.

### If Issues Are Found

The Results page should show:

- What OpenEditor changed
- Any issues that were found
- Anything that may still need the user's attention
- An option to download the processed document

### If No Issues Are Found

The Results page should still be shown.

The user can instead see a success message such as:

> Your manuscript has been processed successfully and no major issues were found.

---

## 6. Download

Once the manuscript is ready, the user can download the processed document.

After downloading, they can either finish using OpenEditor or return to the upload screen to process another manuscript.

If the user tries to go back before downloading the current document, OpenEditor should warn them first.

For example:

> Have you downloaded your processed manuscript? This file will not be saved once you start another document.

---

## 7. Document History

OpenEditor will not keep a history of previously processed documents for the MVP.

This means there will not be:

- A previous documents page
- A document library
- An upload history
- A queue of previously processed files

The current filename can be shown while processing, but old documents will not be stored for the user to return to later.

---

## 8. Advanced Scenarios and Edge Cases

### Unsupported `.rtf` File

**Scenario:** The user uploads an `.rtf` file.

**Expected behaviour:** Reject the file and ask the user to upload a supported Microsoft Word document instead.

---

### Malicious `.bat` File

**Scenario:** Someone tries to upload a `.bat` script.

**Expected behaviour:** Reject the file before it reaches the document-processing engine.

---

### Fake `.docx` File

**Scenario:** Someone renames a malicious file to make it look like a `.docx` document.

**Expected behaviour:** OpenEditor should check that the file is actually a valid Word document rather than only checking the filename.

---

### File Over 20 MB

**Scenario:** The user uploads a file larger than the allowed size.

**Expected behaviour:** Reject the upload and clearly show the 20 MB limit.

---

### Manuscript Over Word Limit

**Scenario:** The user uploads a very large manuscript or an entire book.

**Expected behaviour:** Stop the document before processing and explain that it is over the manuscript word limit.

---

### Corrupted Document

**Scenario:** OpenEditor cannot properly read the uploaded Word document.

**Expected behaviour:** Show an error and ask the user to check the document and upload it again.

---

### Password-Protected Document

**Scenario:** The uploaded Word document is password protected.

**Expected behaviour:** Ask the user to upload an unlocked version of the document.

---

### Upload Fails

**Scenario:** The user's internet connection drops while the document is uploading.

**Expected behaviour:** Keep the user on the upload page and allow them to retry.

---

### Processing Fails

**Scenario:** Something goes wrong while OpenEditor is processing the manuscript.

**Expected behaviour:** Show a clear error instead of leaving the user on the loading screen.

---

### Processing Times Out

**Scenario:** Processing reaches the 10-minute timeout.

**Expected behaviour:** Show a timeout message and allow the user to try again.

---

### User Presses Cancel

**Scenario:** The user cancels while processing is happening.

**Expected behaviour:** Stop processing if the backend supports it and return the user to the upload screen.

---

### No Issues Found

**Scenario:** OpenEditor finishes processing and nothing needs to be flagged.

**Expected behaviour:** Still show the Results page with a clear success message.

---

### User Leaves Before Downloading

**Scenario:** The user tries to process another manuscript before downloading the current result.

**Expected behaviour:** Show a warning reminding them to download the current file first.

---

### User Wants Previous Documents

**Scenario:** The user wants to see a manuscript they processed earlier.

**Expected behaviour:** Previous document history is not available for the MVP. The user will need to use their downloaded copy or upload the manuscript again.

---

### MemberPress Session Expires

**Scenario:** The user's MemberPress session expires.

**Expected behaviour:** The user should be asked to log in again before starting another upload.

---

## 9. Frontend Pages and States

Based on the current user flow, the main OpenEditor screens should be:

### Upload Page

- Upload manuscript
- Show upload rules
- Show validation errors

### Processing Page

- Show filename
- Show progress/loading
- Show article carousel
- Cancel processing if supported
- Handle timeout

### Results Page

- Show changes
- Show flagged issues
- Show successful checks
- Provide the download option

### Download / Process Another

- Download processed manuscript
- Return to the start
- Warn the user if they have not downloaded the current file

Most errors do not need their own full page. They can be shown using error messages, warning boxes or pop-ups.

---

## 10. UX Handoff

The User Flow and advanced scenarios should be reviewed with Zac before the frontend design is finalised.

BA and UX should agree on:

- Which screens need to be built
- Which errors can appear on existing screens
- How Cancel should work and look
- How the timeout should be shown
- How upload errors should appear
- What the Results page should show when there are no issues
- How users are warned before leaving without downloading
- How MemberPress access connects to OpenEditor

Once these are agreed, the final design can be handed over to Dev.